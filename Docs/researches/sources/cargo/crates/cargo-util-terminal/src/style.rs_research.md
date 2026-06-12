# Research: sources/cargo/crates/cargo-util-terminal/src/style.rs
## Purpose
- Defines the shared style palette Cargo terminal output uses for statuses, diagnostics, dependency kinds, and update summaries.

## Important APIs/data structures
- Exposes `Style` constants such as `HEADER`, `ERROR`, `WARN`, `NOTE`, `TRANSIENT`, and dependency-kind styles like `DEP_NORMAL`, `DEP_BUILD`, `DEP_DEV`, and `DEP_FEATURE`.
- Some constants alias `annotate_snippets` defaults while others compose explicit `anstyle` colors and effects.

## Control flow
- No runtime control flow exists; this is a static palette module.
- Callers import these constants to keep CLI rendering consistent across status lines and diagnostic output.

## Dependencies
- Uses `anstyle::*` and `annotate_snippets::renderer` default style constants.

## Integration points
- `shell.rs` uses these styles for status, warning, error, and transient output.
- Other terminal-rendering code can use the dependency/update styles to align with Cargo's visual language.

## Risks
- Changing a constant here changes appearance across the entire CLI surface.
- A mix of direct `anstyle` values and borrowed `annotate_snippets` defaults means visual consistency depends on both crates remaining compatible.

## Test/build signals
- No local tests.
- Build-time safety is limited to type correctness of `Style` constants.
