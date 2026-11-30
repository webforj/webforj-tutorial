
# webforJ Customer Management Tutorial App (Spring Boot)

This project demonstrates how to build a customer management app using the **webforJ framework** with Spring Boot. The app showcases modern web UI development while leveraging Spring’s backend ecosystem, including dependency injection, service layers, and data management.

For a complete step-by-step guide to building this app, see the **[webforJ Tutorial](https://docs.webforj.com/docs/introduction/tutorial/overview)**.

---

## Prerequisites

To run the app, ensure the following tools are installed:

- Java 21 or higher
- BBj 26.03 when running with local BBjServices
- Maven
- A Java IDE (e.g., IntelliJ IDEA, Eclipse, VSCode)
- Web browser
- Git (recommended)

---

## Project Structure

```bash
webforj-tutorial
│   .gitignore
│   LICENSE
│   README.md
│   tree.txt
│
├───1-creating-a-basic-app
├───2-working-with-data
├───3-routing-and-composites
├───4-observers-and-route-parameters
├───5-validating-and-binding-data  
└───6-integrating-an-app-layout 
```

## Running the App (Spring Boot)

1. Navigate to the desired step directory (e.g., `1-creating-a-basic-app`):
	```sh
	cd 1-creating-a-basic-app
	```
2. Start the Spring Boot application:
	```sh
	mvn
	```
3. Open your browser and go to [http://localhost:8080](http://localhost:8080).

## Testing this step with TestBed

### Test the complete app and its layout

Launch the full Application with app rather than registering individual views. This includes the routes discovered by Routify and their MainLayout outlet. Scope the heading locator within the layout, click About and Dashboard, and check that navigation updates the heading while keeping the layout attached.

The runnable example combines Spring and TestBed:

```java
@SpringBootTest
@ActiveProfiles("test")
@WebforjTest(app = Application.class)
@Transactional
class ApplicationLayoutTest {
  // See the complete example linked below.
}
```

```java
var layout = ComponentLocator.of(MainLayout.class).locate();
UserInteraction.click(ComponentLocator.of(AppNavItem.class).byText("About").locate());
verifyThat(ComponentLocator.of(H1.class).within(layout).locate()).hasText("About");
verifyThat(layout).isAttached();
```

Read the complete [ApplicationLayoutTest.java](src/test/java/com/webforj/tutorial/ApplicationLayoutTest.java) example, including its imports and assertions. Run it from this step directory:

```sh
mvn test
```

Each method gets a fresh TestBed page. The test profile disables development tools. Spring keeps its context and service beans across methods; `@Transactional` rolls back each test’s database changes, keeping the seed data available for the next method. Browser tests are still needed to check CSS, responsive layout, and browser behavior.

For the underlying APIs, see [TestBed](https://docs.webforj.com/docs/testing/testbed/overview) and [Spring testing](https://docs.webforj.com/docs/integrations/spring/testing).

## Project Highlights

- **Spring Boot integration:** Autowire Spring beans directly into webforJ views and components.
- **Data binding and validation:** Use standard Java validation annotations and webforJ data binding features.
- **Spring Data support:** Connect UI components to your data layer using Spring repositories.
- **Hot reload:** Automatic browser refresh with Spring DevTools.
- **Familiar development:** Continue using Spring annotations like `@Service`, `@Repository`, and `@Component`.
- **Flexible configuration:** Combine `application.properties` with `webforj.conf` for complete control.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Layout styling

The application shell uses `src/main/frontend/app.css`, copied verbatim from
`com.webforj:webforj-archetype-sidemenu:26.03`. Keep its drawer width, header height,
surfaces, and drawer-header divider aligned with that archetype. The drawer title
uses the same heading, subtitle typography, and zero-margin spacing.
`css/card.css` supplies the tutorial-specific customer form styling.
