# Research: sources/gcc/libgcc/config/avr/libf7/f7wraps.sh

## Purpose
This shell generator emits chunks of `f7-wraps.h`, the assembly wrapper layer that maps standard libgcc/libm entry points onto LIBF7 operations. Its job is to encode wrapper boilerplate by function signature class instead of maintaining a handwritten assembly file.

## Important APIs/Data Structures
- Mode selector `what`.
- Wrapper families:
  - `header`
  - `xd_libgcc`
  - `dx_libgcc`
  - `ddd_libgcc`
  - `xdd_libgcc_cmp`
  - `dd_math`
  - `xd_math`
  - `ddd_math`
  - `ddx_math`
- Shared emitted structure: comments describing exported names, `#ifdef F7MOD_D_<name>_` guards, `_DEFUN`/`_ENDF`, symbol-address loads into `ZH:ZL`, and `F7jmp call_*`.

## Control Flow
The script shifts off the `what` mode, records whether the remaining argument list is empty for comment rendering, and dispatches through a `case`. Each branch prints a standardized comment block and then loops over the passed function names, emitting assembly wrappers with the correct calling-shape adapter. Unknown modes exit with status 1.

## Dependencies
- Requires a POSIX shell and standard text utilities.
- Assumes the including assembly environment defines macros such as `_DEFUN`, `DALIAS`, `LALIAS`, `F7_NAME`, and `F7jmp`.
- Consumes function-group inventories from `libf7-common.mk`.
- Produces content intended for inclusion in `libf7-asm.sx`.

## Integration Points
- This script is the generator behind `f7-wraps.h`; its signature-class branches correspond directly to the wrapper groups listed in `libf7-common.mk`.
- It enforces the link between `F7MOD_D_*` module flags and emitted wrapper symbols.
- Math wrapper modes emit weak alias directives for plain and `l`-suffixed names, tying it into libm symbol policy.

## Risks
- The emitted wrapper body is small, so any generation bug is replicated across many exported symbols.
- Signature families are encoded by mode name; selecting the wrong mode for a function silently produces ABI-incompatible wrappers.
- Empty argument lists are tolerated for comment output, so missing function inventories can degrade into “no wrappers emitted” rather than a hard failure.

## Test/Build Signals
- `exit 1` on unknown mode is the only explicit validation path.
- The generated comments label whether wrappers are “usually in libgcc” or “usually in libm”, which helps confirm the intended export class.
- Each branch emits `F7MOD_D_*` guards, making generated coverage easy to correlate with build-module selection.
