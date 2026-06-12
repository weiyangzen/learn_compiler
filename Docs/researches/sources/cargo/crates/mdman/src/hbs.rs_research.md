# Research: sources/cargo/crates/mdman/src/hbs.rs

## Purpose
Runs the Handlebars preprocessing layer for `mdman`, including custom helpers and decorators used to express options blocks, man-page links, and local template variables.

## Important APIs/data structures
- `expand(file, formatter) -> Result<String, Error>`: main entrypoint.
- Helper implementations:
  - `OptionsHelper`
  - `OptionHelper`
  - `ManLinkHelper`
  - `set_decorator`
  - `lower` helper macro
- Context mutators: `in_options`, `set_in_context`, `remove_from_context`.

## Control flow
- `expand` configures a `Handlebars` instance in strict mode, registers helpers/decorator, loads the main template and sibling `includes/` directory, injects `man_name` from the input filename, and renders `"template"`.
- `OptionsHelper` forbids nesting, sets an internal context flag, emits formatter-specific start/end markers, and renders the block body.
- `OptionHelper` requires the options-context flag, validates string params and non-empty body, normalizes newlines, fetches `man_name`, then delegates final rendering to the chosen formatter.
- `ManLinkHelper` validates two arguments, coerces section to `u8`, and asks the formatter to linkify it.
- `set_decorator` writes hash values into the current JSON context.

## Dependencies
- Internal: `crate::format::Formatter`.
- External: `anyhow`, `handlebars`, `serde_json`.
- Std: `HashMap`, `Path`.

## Integration points
- Called first by `mdman::convert` before markdown parsing.
- Formatter implementations must support both option-block sentinels and man-link conversion because helpers delegate to them directly.
- `tests/invalid.rs` specifically targets helper validation errors.

## Risks
- Context manipulation clones and rewrites the whole JSON object, which is simple but not especially cheap.
- Several invariants panic instead of returning recoverable errors, such as unexpected non-object contexts or missing `man_name`.
- The custom `__MDMAN_IN_OPTIONS` flag is stringly-typed and could collide if reused carelessly.

## Test/build signals
- Invalid tests cover nested options and option-outside-options errors.
- Compare tests cover successful helper expansion, includes, variable setting, and man-link rewriting.
