# Research: sources/gcc/gcc/config/arc/arc-c.def

## Purpose
This `.def` file is the table of ARC C preprocessor builtins. It centralizes the mapping from backend feature predicates and option state to public macros like `__ARC700__`, `__ARC_SIMD__`, and FPU capability markers.

## Important APIs/Data Structures
- Uses the `ARC_C_DEF(NAME, CONDITION)` X-macro contract.
- Covers architecture identity macros, ISA-extension macros, multiplier/FPU detail macros, compatibility aliases, and legacy/deprecated names.
- Encodes condition logic directly in the table, for example `TARGET_SIMD_SET`, `TARGET_FP_SP_BASE`, or `arc_mpy_option == 9`.

## Control Flow
- The file itself does not compile independently.
- `arc-c.cc` includes it after defining `ARC_C_DEF` so each row becomes a `def_or_undef_macro` call against the active target configuration.
- The result is a full pass over the table during builtin emission.

## Dependencies
- Depends on backend predicates and variables like `TARGET_ARC700`, `TARGET_HS`, `TARGET_DIVREM`, `arc_mpy_option`, and `unaligned_access`.
- Assumes the includer provides a macro with the right signature.

## Integration Points
- Acts as a declarative data source for ARC frontend-visible feature macros.
- Closely tied to `arc-options.def`, `arc-cpus.def`, and backend option processing because its conditions reference the final feature state those files help produce.

## Risks
- Macro names here become contract surface for user code, system headers, and intrinsic headers; renaming or removing them can be source-breaking.
- Some entries are deprecated aliases retained for compatibility, so cleanup work must account for downstream usage.
- Table conditions can become inconsistent with the real hardware model if backend predicates evolve without updating this file.

## Test/Build Signals
- Preprocessor macro dump tests for representative `-mcpu`, `-march`, `-mfpu`, `-msimd`, and endianness combinations are the relevant checks.
- Because the file is table data, syntax mistakes usually appear when `arc-c.cc` compiles, while semantic mistakes need dedicated macro-visibility tests.
