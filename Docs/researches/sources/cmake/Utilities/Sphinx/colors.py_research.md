# Research: sources/cmake/Utilities/Sphinx/colors.py

## Purpose
This Python module defines the custom Pygments style used by the CMake Sphinx domain when rendering syntax-highlighted CMake signatures and examples. Its role is purely presentational: it maps token classes to colors and font styles so generated documentation has a consistent CMake-specific visual identity.

## Important APIs/Data Structures
- `CMakeTemplateStyle(Style)` is the only exported class.
- Class attributes `background_color` and `default_style` configure global style behavior.
- The `styles` dictionary maps token types such as `Name.Function`, `Name.Variable`, `Name.Attribute`, and `Comment` to CSS style strings.

## Control Flow
- There is no runtime control flow beyond class definition and module import.
- Consumers import the class and let Pygments inspect the `styles` mapping during formatter setup.

## Dependencies
- It depends on `pygments.style.Style` and token classes from `pygments.token`.
- Its token choices align with the custom lexer behavior defined in `Utilities/Sphinx/cmake.py`.

## Integration Points
- The color map is an integration layer between the custom CMake lexer/token taxonomy and the generated HTML/CSS emitted by Sphinx/Pygments.
- Names like `Name.Attribute` for paths/URLs and `Name.Tag` for `${...}` are meaningful only because the custom lexer assigns those token classes consistently.

## Risks
- Presentation drift can occur if lexer token assignments change without updating this palette, leaving some syntax classes visually misleading or unstyled.
- Because the module is static data only, errors are mostly aesthetic and may not surface until documentation is rendered.

## Test/Build Signals
- The practical signal is rendered documentation: token classes should display with distinct colors matching their intended semantic categories.
- Import-time failures would show up quickly during Sphinx startup because the module is tiny and has no fallback path.
