# Research: sources/gcc/gcc/config/avr/gen-avr-mmcu-texi.cc

## Purpose
`gen-avr-mmcu-texi.cc` generates Texinfo documentation for the AVR `-mmcu=` option. It turns the AVR MCU table into grouped, sorted manual text so the GCC manual can document supported devices by architecture.

## Important APIs/Data Structures
- `mcus[]`: temporary array of MCU pointers collected for one architecture group.
- `c_prefix(...)`: classifies device names into broad families like `attiny`, `atmega`, `atxmega`, `ata`, `at90`, and `avr`.
- `c_number(...)`: extracts aligned digit groups to improve sort order.
- `comparator(...)`: sorts devices first by family prefix, then flash size, then digit groups, then lexical order.
- `print_mcus(...)`: prints one `@var{mcu}=` list and checks for duplicates.

## Control Flow
- `main()` prints Texinfo prologue text, then iterates `avr_mcu_types`.
- Architecture entries are recognized by `mcu->macro == NULL`; when one appears, the accumulated device list for the previous architecture is flushed.
- For each architecture, the generator looks up corresponding `avr_texinfo` documentation text and emits an `@item` section.
- Device entries are accumulated and finally sorted through `qsort` plus `comparator`.
- Duplicate device names are treated as fatal consistency errors.

## Dependencies
- Depends on AVR device and architecture metadata from `avr-devices.cc`.
- Depends on an `avr_texinfo` table referenced in this file but defined elsewhere in the included metadata set.
- Uses only standard C library facilities plus the included AVR tables.

## Integration Points
- Produces generated manual content for GCC documentation rather than runtime compiler behavior.
- Shares the same device inventory foundation used by [`gen-avr-mmcu-specs.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/gen-avr-mmcu-specs.cc), so documentation and specs generation are expected to stay aligned.

## Risks
- Sorting policy is custom and nontrivial; a change can reorder manual output unexpectedly and make supported-device lookup less intuitive.
- Duplicate detection is important because the tool otherwise silently documents conflicting entries.
- Because architecture boundaries are detected through `macro == NULL`, any metadata format change there would break grouping.

## Test/Build Signals
- Build signal: host-side documentation generator.
- Good checks are stable-output tests and duplicate-entry tests.
- Consistency checks between documented device names and generated specs/device lists are high-value because they share the same source tables.
