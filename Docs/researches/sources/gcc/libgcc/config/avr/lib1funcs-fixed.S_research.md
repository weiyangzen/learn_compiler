# Research: sources/gcc/libgcc/config/avr/lib1funcs-fixed.S

## Purpose
This large AVR assembly source implements libgcc fixed-point runtime support: conversions to/from float, fractional and fixed-point multiplication/division, saturation helpers, rounding helpers, and small support symbols for AVR fixed-point modes.

## Important APIs/data structures
- Float conversion helpers: `__fractqqsf`, `__fractuqqsf`, `__fracthqsf`, `__fractuhqsf`, `__fracthasf`, `__fractuhasf`, `__fractsqsf`, `__fractusqsf`, `__fractsasf`, `__fractusasf`, and inverse `__fractsf*` families.
- Multiplication helpers across widths and signedness: `__mulqq3`, `__mulhq3`, `__muluhq3`, `__mulha3`, `__muluha3`, `__mulusa3`, `__mulsa3`, `__usmuluha3`, `__ssmulha3`, `__usmulusa3`, `__ssmulsa3`.
- Division helpers: `__divqq3`, `__udivuqq3`, `__divhq3`, `__udivuhq3`, `__divha3`, `__udivuha3`, `__divsa3`, `__udivusa3`, plus internal helpers like `__divqq_helper` and `__udivuha3_common`.
- Saturation helpers: `__ssabs_*`, `__ssneg_*`, `__usadd_8`, `__ussub_8`, `__ssadd_8`, `__sssub_8`, `__clr_8`, `__sbc_8`.
- Rounding helpers: `__mask1`, `__addmask_2`, `__addmask_4`, `__roundqq3`, `__rounduqq3`, `__roundhq3`, `__rounduha3`, `__roundsq3`, `__roundusa3`, `__rounddq3`, `__rounduta3`, `__round_x8`, and related constant-width helpers.
- Utility symbol: `__ret`.

## Control flow
- The file is heavily partitioned by `L_*` feature selectors so libgcc can assemble only the needed routines.
- Early sections convert fixed-point formats to/from software float by reusing generic float helpers such as `__floatsisf`, `__floatunsisf`, `__fixsfsi`, and `__fixunssfsi`, then adjusting exponents to reposition the binary point.
- Multiplication sections use either hardware MUL-based widening arithmetic or software shift/add loops depending on `__AVR_HAVE_MUL__`, then round and saturate according to TR 18037-style fixed-point semantics.
- Division helpers use restoring-division loops that shift dividend and quotient state through registers, with signed wrappers normalizing signs before and after unsigned core routines.
- Saturation helpers detect overflow via condition flags and replace results with signed or unsigned extrema as required.
- Rounding helpers compute a mask or addend from the requested rounding point, add half-ULP-style bias, detect overflow, and clear fractional bits beyond the chosen precision.
- Many routines share internal helpers and register conventions rather than standalone prologues, so cross-section symbol reuse is common.

## Dependencies
- Depends on AVR libgcc macro conventions such as `DEFUN`, `ENDF`, `FALIAS`, `XCALL`, `XJMP`, `wmov`, `NEG2`, `NEG4`, and generic helper symbols like `__mulhisi3`, `__umulhisi3`, `__mulsidi3`, `__negsi2`, `__negdi2`, and `__ashldi3`.
- Build behavior depends on AVR target capability macros, especially `__AVR_HAVE_MUL__` and `__AVR_TINY__`.
- Interacts with fixed-point constants such as `__QQ_FBIT__`, `__SA_FBIT__`, `__UTA_FBIT__`, and similar mode-specific definitions.

## Integration points
- Provides the runtime implementations behind GCC AVR fixed-point lowering and some direct machine-description calls from `avr-fixed.md`.
- Reuses generic float and integer libgcc helpers, making it part of a larger libgcc runtime graph rather than an isolated fixed-point library.
- Alias definitions for TA/UTA and signed/unsigned saturating operations align this file with AVR mode naming in the compiler backend.

## Risks
- The file encodes many ABI-specific register assignments manually; incorrect edits can break calling conventions without obvious assembler errors.
- Signedness, saturation, and rounding semantics vary by routine and sometimes by hardware-MUL availability, so behavior drift is easy if common helpers are changed naively.
- Shared helper routines and fallthroughs mean local changes can alter multiple exported symbols.
- AVR tiny/non-tiny and MUL/non-MUL splits create multiple behavioral variants that all need validation.

## Test/build signals
- The dedicated `.text.libgcc.fixed` section indicates these routines are grouped intentionally as fixed-point runtime support.
- Rich `L_*` gating demonstrates libgcc’s per-routine object generation strategy.
- Comments document error bounds and TR 18037 corner cases, giving concrete behavioral expectations for multiplication and rounding paths.
