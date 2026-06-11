# Research: sources/bpf-next/arch/riscv/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/Makefile`
Purpose: architecture-specific compile/link rules, ISA string construction, boot target definitions, VDSO preparation, and install/help targets for RISC-V kernels.

Important symbols/configuration: `LDFLAGS_vmlinux` with `-z norelro`, PIE/relocatable handling, dynamic ftrace patchable-entry flags, ABI selection (`-mabi=lp64`/`ilp32`), `BITS`, `UTS_MACHINE`, `riscv-march-*` composition, `KBUILD_BASE_ISA`, `CC_FLAGS_FPU`, `-mno-save-restore`, `-mstrict-align`, stack protector TLS prepare rule, `KBUILD_IMAGE`, `BOOT_TARGETS`, `vdso_prepare`.

Dependencies/integration: tightly coupled to `Kconfig`; prepares flags for C/asm/Rust, boot image naming consumed by `boot/Makefile`, and VDSO builds under `arch/riscv/kernel/*vdso*`.

Risks: ISA-string rewriting is subtle, especially around `F/D/V`, `zicsr/zifencei`, and toolchain-specific extension support. Early/relocatable code has special constraints. Wrong flags here can produce non-bootable binaries or mismatched runtime assumptions.

Study notes: if debugging build/ABI issues, start here; `KBUILD_BASE_ISA` is especially important because C and asm intentionally get different `-march` strings.
