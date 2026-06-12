# Research: sources/gcc/libgcc/config/avr/lib2funcs.c

## Purpose
This file implements a small set of AVR-specific helper functions that GCC needs as addressable symbols, especially for fixed-point builtins. Instead of one monolithic library object, the file is compiled multiple times with different `L_*` macros so each build produces one specialized helper.

## Important APIs/Data Structures
- Fixed-point type maps: `fx_hr_t`, `fx_r_t`, `fx_lr_t`, `fx_llr_t`, unsigned `_Fract` and `_Accum` variants.
- Integer type maps used by mode suffixes: `int_hr_t`, `int_r_t`, `int_lr_t`, `int_llr_t`, and unsigned variants.
- Mode-to-integer aliases: `int_qi_t`, `int_hi_t`, `int_si_t`, `int_di_t`, `uint_qi_t`, `uint_hi_t`, `uint_si_t`, `uint_di_t`.
- Round helper generator under `L_round`: `__round<suffix>`.
- Signed count-leading-sign-bits helpers: `__clrsbqi2`, `__clrsbdi2`.
- Signed count-leading-sign wrappers under `L_countls`: `__countls<mode>2`.
- Unsigned count-leading-zero wrappers under `L_countlsu`: `__countlsu<mode>2`.

## Control Flow
The file’s top half establishes type aliases so one macro expansion can target many AVR fixed-point modes. Each compiled object then enters one of several feature blocks depending on the `L_*` macro supplied by `lib2-object.mk`. The `round` specialization is a direct wrapper around `__builtin_avr_round<FX>`. The `clrsb` helpers normalize negative values by bitwise inversion, check zero as a special case, then use `__builtin_clz` or `__builtin_clzll`. The `countls` wrappers return `__INT8_MAX__` on zero and otherwise delegate to the appropriate sign-bit or leading-zero primitive.

## Dependencies
- Depends on GCC fixed-point language extensions (`_Fract`, `_Accum`) and AVR builtins such as `__builtin_avr_round*`.
- Depends on generic builtins `__builtin_clz` and `__builtin_clzll`.
- Build-time dependency on macro selectors `L_round`, `L_countls`, `L_countlsu`, `L__clrsbqi`, `L__clrsbdi`, and `L_LABEL`.
- Object-generation dependency on `lib2-object.mk`.

## Integration Points
- Supplies real function symbols for builtins that GCC may need to take the address of, not just inline-expand.
- The `L_LABEL` mechanism couples this file directly to the make fragment that chooses which suffix/mode to instantiate.
- The exported names follow libgcc/libbuiltin naming conventions such as `__countls...2` and `__clrsb...2`.

## Risks
- The file relies on GCC fixed-point extensions; portability outside GCC-targeted builds is not a goal.
- The zero special case is intentionally nonstandard relative to raw `clz`/`clrsb` primitives; callers assume the sentinel `__INT8_MAX__`.
- Because one source is compiled many times, accidental edits can impact many generated symbols at once.
- Mode/type aliasing must remain consistent with AVR backend expectations or the helper signatures become wrong even if the code still compiles.

## Test/Build Signals
- Successful builds should produce multiple small objects from this single source via different `-DL_*` settings.
- The function bodies are thin wrappers around builtins, so assembler output should mainly reflect direct builtin lowering.
- The comment example about returning `__builtin_avr_countlsr` as a function pointer is a clear behavioral signal for why these symbols must exist.
