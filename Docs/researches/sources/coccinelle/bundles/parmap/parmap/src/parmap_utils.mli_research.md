# Research: sources/coccinelle/bundles/parmap/parmap/src/parmap_utils.mli

## Purpose
Exports the small Parmap utility surface used elsewhere in the library while hiding implementation details.

## Important APIs/Data Structures
- Logging: `log_error`.
- List helpers: `append_tr`, `concat_tr`, `fold_right`.
- Miscellaneous helpers: `range`, `tempfd`.

## Control Flow
This interface groups internal-support functions rather than user-facing primitives. It signals that these helpers are shared across compilation units.

## Dependencies
The only explicit external type in the signature is `Unix.file_descr`.

## Integration Points
Other Parmap modules can use this interface to access stable helper definitions without depending on implementation internals or copy-pasting utility logic.

## Risks
The interface is small, so the main risk is semantic misunderstanding of helpers like `range` or the custom `fold_right`.

## Test/Build Signals
Build validation is ordinary signature matching. Runtime signals come from whichever Parmap paths rely on these helpers.
