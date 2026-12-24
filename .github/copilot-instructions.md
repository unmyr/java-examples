# Commit messages rules
* Use conventional commit messages for all commits. The format is: `<type>(<scope>): <description>`.
* Use one of these types:
  * `feat`: add or change user-visible behavior or an external specification.
  * `fix`: correct behavior that does not conform to the intended specification.
  * `refactor`: change implementation without changing externally observable behavior.
  * `docs`: change documentation only.
  * `style`: make formatting or style-only changes without changing behavior.
  * `test`: change tests without changing production behavior.
  * `ci`: change CI/CD automation or build configuration, including build, validation, packaging, release, and deployment steps. Do not use `build` as a type.
  * `chore`: change project or tooling metadata and configuration that does not fit another type, including spelling-check dictionaries. AI assistant instructions and prompts are also `chore`, even when written in Markdown.
* Choose the type based on the primary purpose and behavior of the change, not merely the files it touches. When code changes and accompanying documentation describe the same change, use the code change's type; use `docs` for documentation-only changes. Split unrelated changes into separate commits when practical.
* For the GitHub Pages workflow, use the `pages` scope, e.g. `ci(pages): update site deployment`.
* Use the `copilot-instructions` scope when changing this file.
* Keep the subject focused on what changed. Use the commit body to explain why the change was made, especially when the purpose cannot be inferred from the staged diff alone.
