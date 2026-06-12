# Research: sources/gcc/gcc/config/avr/avr-mcus.def

## Purpose
This file is the declarative master list of supported AVR MCUs and core architecture aliases. It is consumed during the compiler build to generate device-specific specs, documentation, and tables used by `avr-devices.cc`.

## Important APIs/data structures
- Repeated `AVR_MCU(NAME, ARCH, ATTR, MACRO, TDATA, TTEXT, FLASH_SIZE, PM_OFFSET)` macro invocations.
- The file comment documents the meaning of each field and explicitly ties them to `avr_mcu_t`.
- Entries include both core families like `"avr2"`/`"avr5"` and concrete devices like `"atmega328p"` with device macros such as `__AVR_ATmega328P__`.

## Control flow
There is no runtime control flow. Inclusion-time expansion turns the declarative list into:
- compiled MCU tables
- device-specific specs generation inputs
- texinfo documentation, as indicated by the comment about `make avr-mcus`

## Dependencies
- Must be included only after defining the `AVR_MCU` macro.
- Depends on `avr-arch.h` enums and feature bits for `ARCH` and `ATTR`.
- The comment says it should stay synchronized with AVR-LibC and is used by build-time specs generation.

## Integration points
- Expanded into `avr_mcu_types[]` in `avr-devices.cc`.
- Drives startup object naming, device library naming, and device-specific specs file naming.
- Feeds documentation generation for `doc/avr-mmcu.texi`.

## Risks
- This is a large hand-maintained data table, so omissions, duplicate names, wrong attributes, or wrong memory sizes can ripple into multilib selection, library naming, and user-visible predefined macros.
- The comment explicitly notes that the compiler proper mainly uses core entries while the build system uses full device data, so errors may show up in generated specs rather than core compilation.

## Test/build signals
- The file comment provides the build signal directly: `make avr-mcus` regenerates documentation and related artifacts.
- AVR device-spec generation and `-mmcu=<name>` acceptance tests are the most relevant behavioral checks.
