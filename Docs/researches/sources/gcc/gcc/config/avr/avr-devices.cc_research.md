# Research: sources/gcc/gcc/config/avr/avr-devices.cc

## Purpose
This file materializes AVR architecture and device tables declared in `avr-arch.h`. It defines core architecture capability records, texinfo descriptions, the MCU table generated from `avr-mcus.def`, and helpers that expose supported core-architecture information.

## Important APIs/data structures
- `const avr_arch_t avr_arch_types[]`
- `const avr_arch_info_t avr_texinfo[]`
- `const avr_mcu_t avr_mcu_types[]`
- `avr_inform_core_architectures(void)`
- `avr_get_parch(const char *mcu)`
- Internal helper `avr_archs_str()`

## Control flow
- Static initialization builds the architecture table, texinfo descriptions, and MCU list.
- `avr_archs_str` walks `avr_mcu_types[]` and collects entries with `macro == NULL`, treating them as core architecture names rather than concrete devices.
- `avr_inform_core_architectures` reports the supported core list through GCC diagnostics.
- `avr_get_parch` performs a linear name lookup over `avr_arch_types[]`.

## Dependencies
- Depends on `avr-arch.h` for struct definitions and enum ordering.
- Expands `avr-mcus.def` through the `AVR_MCU` macro to populate `avr_mcu_types[]`.
- Uses GCC utilities such as `concat`, `inform`, and `input_location` outside the documentation-generation path.

## Integration points
- Supplies runtime tables used elsewhere in the AVR backend for architecture lookup and diagnostics.
- Serves documentation generation through the `IN_GEN_AVR_MMCU_TEXI` conditional path and the `avr_texinfo` table.
- Converts the declarative MCU list into compiled target metadata.

## Risks
- The file depends on `enum avr_arch_id` ordering matching table ordering, as the comment states.
- The distinction between core architectures and concrete devices hinges on `macro == NULL`, which is compact but easy to misuse.
- Generated/device-table drift from `avr-mcus.def` or `avr-arch.h` would affect diagnostics and backend selection.

## Test/build signals
- AVR backend builds validate table shape and macro expansion from `avr-mcus.def`.
- Diagnostics or documentation generation that list supported architectures provide useful behavioral signals.
