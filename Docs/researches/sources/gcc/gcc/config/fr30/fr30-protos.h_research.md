# Research: sources/gcc/gcc/config/fr30/fr30-protos.h

## Purpose
Declares FR30 backend helper functions used by machine descriptions and other target code, with conditional exposure for RTL-only helpers.

## Important APIs/Data Structures
- Frame/prologue APIs: `fr30_expand_prologue`, `fr30_expand_epilogue`, `fr30_compute_frame_size`.
- RTL/printing APIs under `RTX_CODE`: `fr30_check_multiple_regs`, `fr30_print_operand`, `fr30_print_operand_address`, `fr30_move_double`.
- Floating constant helper under `HAVE_MACHINE_MODES`: `fr30_const_double_is_zero`.

## Control Flow
The file is purely declarative. Generated and handwritten backend code includes it to bind calls into `fr30.cc`.

## Dependencies
- Mirrors implementations in `fr30.cc`.
- Uses GCC conditional compilation around `RTX_CODE` and `HAVE_MACHINE_MODES`.

## Integration Points
- Included by FR30 machine-description-generated files and possibly other backend sources.
- Provides the ABI surface between pattern expansion/output code and the C++ target implementation.

## Risks
- Prototype drift can break generated code or lead to signature mismatches.
- Conditional declarations must stay aligned with the compilation units that consume them.

## Test/Build Signals
- Primary signal is clean backend compilation, especially of generated files that call these helpers.
- Regressions would show up quickly as compile errors when `fr30.md`-generated code is rebuilt.
