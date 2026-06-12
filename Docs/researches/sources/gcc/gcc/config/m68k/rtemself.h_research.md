# Research: sources/gcc/gcc/config/m68k/rtemself.h

## Purpose
This header is a narrow RTEMS-on-m68k target override layer. Its only job in the visible subset is to replace the generic `TARGET_OS_CPP_BUILTINS` definition inherited from `m68kemb.h` with RTEMS-specific preprocessor builtins and assertions for ELF targets.

## Important APIs/Data Structures
`TARGET_OS_CPP_BUILTINS()` is the key macro. It emits:
- `builtin_define_std ("mc68000")`
- `builtin_define ("__USE_INIT_FINI__")`
- `builtin_define ("__rtems__")`
- `builtin_assert ("system=rtems")`

No structs, enums, or callable backend helpers are defined here.

## Control Flow
There is no runtime control flow. During GCC target configuration and preprocessing setup, the target hook macro expands into a `do { ... } while (0)` block that registers architecture and OS feature macros with the C preprocessor.

## Dependencies
The file depends on GCC target macro infrastructure already having defined:
- `builtin_define_std`
- `builtin_define`
- `builtin_assert`
- a previous `TARGET_OS_CPP_BUILTINS` from `m68kemb.h`, which it explicitly undefines

## Integration Points
Integration is through GCC’s target preprocessing phase. Front ends that ask the target for OS builtins will receive RTEMS-specific identifiers from this macro. The `__USE_INIT_FINI__` define also signals downstream runtime or startup code expectations around `.init`/`.fini` support.

## Risks
The file is intentionally minimal, so the main risk is omission rather than algorithmic failure:
- If RTEMS or m68k feature macros expected by headers change, this file may under-define the environment.
- `mc68000` is emitted unconditionally, which may blur distinctions between m68k variants if other files expect more precise CPU tagging.
- The comment notes the macro was originally defined in `m68kemb.h`; include-order mistakes would silently change behavior.

## Test/Build Signals
Useful signals from this file are preprocessor-level:
- Successful target preprocessing should expose `__rtems__` and `mc68000`.
- Builds relying on `.init`/`.fini` conventions should see `__USE_INIT_FINI__`.
- There are no direct compile-time guards or diagnostics in this file, so failures would likely appear as missing builtin macros in target-specific headers or tests.
