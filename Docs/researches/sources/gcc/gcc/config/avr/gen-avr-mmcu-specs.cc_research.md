# Research: sources/gcc/gcc/config/avr/gen-avr-mmcu-specs.cc

## Purpose
`gen-avr-mmcu-specs.cc` is a generator program that emits per-device `specs-<mcu>` files for the AVR driver. Those specs files encode compile, assemble, link, and preprocessor defaults derived from AVR device metadata and configured toolchain capabilities.

## Important APIs/Data Structures
- `struct McuInfo`: normalizes device/core properties such as architecture, device-vs-arch classification, FLMAP support, rodata placement, CVT support, and an extracted vendor device name.
- `diagnose_mrodata_in_ram(...)`: writes device-specific diagnostics for `-m[no-]rodata-in-ram`.
- `print_mcu(...)`: emits one specs file for a device or architecture entry.
- `main()`: iterates `avr_mcu_types` and calls `print_mcu`.
- Static documentation strings `header`, `help_copy_paste`, and `help_dev_lib_name` become comments inside generated specs files.

## Control Flow
- The program includes AVR device tables and target configuration macros, then iterates every MCU description.
- `McuInfo` computes derived feature flags from raw metadata.
- `print_mcu` locates the architecture-level base entry for the current MCU, opens `specs-<name>`, derives feature-specific spec fragments, and emits named subspec sections.
- It emits sections for cc1 defaults, assembler options, linker options, self-spec rewriting, and CPP macro definitions.
- When AVR-LibC is enabled and the entry is a concrete device, it additionally emits `*avrlibc_startfile` and `*avrlibc_devicelib`.

## Dependencies
- Includes [`specs.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/specs.h) and conditionally [`avrlibc.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avrlibc.h) to keep generated specs aligned with driver defaults.
- Consumes AVR device metadata from `avr-devices.cc` and target feature macros from `tm.h`; those are referenced but not inspected here.
- Its output is later selected by [`driver-avr.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/driver-avr.cc).

## Integration Points
- Produces the `device-specs/specs-<mmcu>` files that `avr-gcc` loads through the driver spec function path.
- Supplies subspecs consumed by [`avrlibc.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avrlibc.h), notably `avrlibc_startfile` and `avrlibc_devicelib`.
- Encodes rodata/FLMAP/CVT/SP-width policy that must match backend assumptions in [`avr.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avr.h).

## Risks
- This generator duplicates or re-materializes policy already present in spec headers; drift between generated content and runtime spec macros would be hard to diagnose.
- Many emitted decisions are architecture- and toolchain-capability-sensitive, especially FLMAP and rodata placement. A wrong feature probe yields incorrect compile or link defaults.
- It writes files directly into the current directory, so build-system invocation context matters.

## Test/Build Signals
- Build signal: this is a standalone host generator, not target runtime code.
- Strong validation is golden-file generation for representative devices and architectures, especially AVR-LibC and FLMAP-capable variants.
- Link and preprocess integration tests should confirm that generated `*cpp`, `*link_*`, and `*self_spec` fragments produce expected macros and linker options.
