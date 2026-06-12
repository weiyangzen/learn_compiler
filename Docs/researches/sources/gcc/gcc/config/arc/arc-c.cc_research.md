# Research: sources/gcc/gcc/config/arc/arc-c.cc

## Purpose
This file implements ARC preprocessor builtin emission. It translates the currently selected ARC target configuration into predefined macros visible to user code and headers.

## Important APIs/Data Structures
- `def_or_undef_macro(cpp_reader *pfile, const char *name, bool def_p)` is a local helper that either defines or undefines a macro based on a condition.
- `arc_cpu_cpp_builtins(cpp_reader *pfile)` is the exported backend hook.
- The file redefines `ARC_C_DEF(NAME, CONDITION)` and includes `arc-c.def` to apply a large table of conditional macro definitions.
- It also emits numeric builtins through `builtin_define_with_int_value` for `__ARC_TLS_REGNO__` and `__ARC_LPC_WIDTH__`.

## Control Flow
- `arc_cpu_cpp_builtins` starts by asserting `cpu=arc` and `machine=arc`, then always defines `__arc__`.
- It includes `arc-c.def`, causing each `ARC_C_DEF` entry to call `def_or_undef_macro` against the live target state.
- After table-driven definitions, it emits TLS and loop-counter widths, endianness macros, and finally a hard-float vs soft-float pair.

## Dependencies
- Depends on GCC cpplib interfaces, `c-family/c-common.h`, target globals such as `arc_tp_regno`, `arc_lpcwidth`, and many `TARGET_*` predicates referenced indirectly through `arc-c.def`.
- Requires the ARC backend to have computed its final option state before builtin emission runs.

## Integration Points
- Registered through the target hook declared in `arc-protos.h` and consumed during preprocessing.
- Source compatibility for ARC headers and intrinsics relies on these builtins matching hardware-feature selection.

## Risks
- Builtins are part of the user-visible ABI surface for conditional compilation; stale or inconsistent definitions can break headers or produce wrong code paths.
- The table-driven include makes it easy to add macros but also easy to forget that undefinition semantics matter for negative cases.
- Numeric builtins like the TLS register number must match backend code-generation reality.

## Test/Build Signals
- Preprocessor tests that dump ARC predefined macros are the strongest signal for correctness.
- A successful build also confirms that all `TARGET_*` predicates and backend globals referenced by `arc-c.def` are in scope and type-correct.
