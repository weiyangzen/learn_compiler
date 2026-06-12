# Research: sources/gcc/gcc/config/m32r/m32r-opts.h

## Purpose
Defines M32R option-level model enums and convenience macros for code-model and small-data-area selection.

## Important APIs/Data Structures
- `enum m32r_model { M32R_MODEL_SMALL, M32R_MODEL_MEDIUM, M32R_MODEL_LARGE }`.
- Model query macros: `TARGET_MODEL_SMALL`, `TARGET_MODEL_MEDIUM`, `TARGET_MODEL_LARGE`, `TARGET_ADDR24`, `TARGET_ADDR32`, `TARGET_CALL26`, `TARGET_CALL32`.
- `M32R_MODEL_DEFAULT`: default code model, normally `M32R_MODEL_SMALL`.
- `enum m32r_sdata { M32R_SDATA_NONE, M32R_SDATA_SDATA, M32R_SDATA_USE }`.
- Small-data query macros: `TARGET_SDATA_NONE`, `TARGET_SDATA_SDATA`, `TARGET_SDATA_USE`.
- `SDATA_DEFAULT_SIZE` and `M32R_SDATA_DEFAULT`.

## Control Flow
There is no executable logic here. The enums and macros are read by backend code to decide:
- address width and call sequence form;
- whether objects qualify for `.sdata`/`.sbss`;
- whether SDA-specific relocations and code sequences should be used.

## Dependencies
- Expects backend globals like `m32r_model_selected` and `m32r_sdata_selected` to exist elsewhere.
- Consumed by `m32r.h` and `m32r.cc`.

## Integration Points
- Included from `m32r.h`.
- `m32r.cc` uses these definitions when encoding symbol model flags and when deciding small-data placement.
- GCC option processing must map user flags like `-mmodel=` and `-msdata=` to the selected enums.

## Risks
- The comments document a nuanced contract between compiler, linker relaxation, and multilib layout; if backend code or linker behavior diverges, code model assumptions break.
- The SDA default and `-G` threshold can create subtle link failures when library objects and user code disagree on size expectations.

## Test/Build Signals
- Useful signals are option parsing tests for `-mmodel=*`, `-msdata=*`, and `-G`, plus assembly/link tests that verify call forms and `.sdata` placement across small/medium/large models.
