# Research: sources/gcc/gcc/config/avr/avr-arch.h

## Purpose
This header defines the core architecture and MCU metadata model for the AVR backend. It provides enums, structs, feature bit definitions, and exported table declarations used to describe AVR core families and concrete devices.

## Important APIs/data structures
- `AVR_MMCU_DEFAULT`
- `enum avr_arch_id`
- `typedef struct avr_arch_t`
- `typedef struct avr_mcu_t`
- `enum avr_device_specific_features`
- `typedef struct avr_arch_info_t`
- Externs: `avr_arch_types[]`, `avr_arch`, `avr_get_parch`, `avr_mcu_types[]`, `avr_inform_core_architectures`

## Control flow
There is no runtime algorithm in this header. It defines the schema used by implementation files:
- architecture IDs index `avr_arch_types[]`
- MCU records point at an architecture ID and carry device-specific feature flags
- feature bits encode capabilities such as compact vector tables, short stack pointers, errata, RMW support, RCALL-only behavior, and FLMAP handling

## Dependencies
- Consumed by AVR backend implementation files such as `avr-devices.cc` and front-end integration in `avr-c.cc`.
- Relies on GCC code including it with standard integer and declaration support.

## Integration points
- Forms the shared contract between generated MCU data (`avr-mcus.def`), architecture tables (`avr-devices.cc`), and code generation decisions elsewhere in the AVR backend.
- Exposes macros and device/architecture feature descriptions used for predefined macros and multilib/device-spec generation.

## Risks
- The header documents several subtle device feature contracts, especially `AVR_ISA_RCALL` and `AVR_ISA_FLMAP`; incorrect interpretation elsewhere can break both compilation and runtime startup behavior.
- Because architecture IDs are used as table indices, ordering stability matters.

## Test/build signals
- AVR target builds validate that all consumers agree on struct layout and enum ordering.
- Device-spec generation and predefined-macro tests are useful because many downstream behaviors hinge on these feature flags.
