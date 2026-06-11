# Research: sources/bpf-next/arch/riscv/Kconfig

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/Kconfig`
Purpose: primary RISC-V architecture configuration definition for Linux: ISA width, MMU, SMP, toolchain capabilities, platform portability, optional ISA extensions, boot options, ACPI/EFI, relocatability, and many arch capability selects.

Important symbols/configuration: core arch symbol `RISCV`; width selectors `ARCH_RV32I`/`ARCH_RV64I`; code model `CMODEL_MEDLOW`/`MEDANY`; many toolchain probes (`TOOLCHAIN_HAS_*`, `AS_HAS_OPTION_ARCH`, `TOOLCHAIN_NEEDS_EXPLICIT_ZICSR_ZIFENCEI`); runtime-detected ISA enablement configs like `RISCV_ISA_V`, `ZABHA`, `ZACAS`, `SVPBMT`, `SVNAPOT`, `ZICBOM`; security/boot configs such as `RELOCATABLE`, `RANDOMIZE_BASE`, `RISCV_USER_CFI`, `EFI`, `BUILTIN_DTB`.

Dependencies/integration: drives Makefile ISA strings, feature patching, errata, crypto acceleration prerequisites, MMU model, ACPI/NUMA support, and boot image behavior. Many `select` lines advertise architecture support into generic kernel subsystems.

Risks: large config surface with heavy coupling to toolchain features and runtime alternatives. Some options intentionally trade portability for performance (`NONPORTABLE`, unaligned access assumptions, compressed ISA, vector ISA). Toolchain version gates are ABI/build-critical.

Study notes: for build behavior, pair this with `arch/riscv/Makefile`; for runtime patching, pair with `alternative-macros.h` and errata files.
