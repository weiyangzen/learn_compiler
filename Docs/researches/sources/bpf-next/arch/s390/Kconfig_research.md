# Research: sources/bpf-next/arch/s390/Kconfig

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/Kconfig`
- Purpose: main s390 architecture configuration, capability selection, CPU generation/tuning choices, memory model, virtualization, crash/kexec support, and architecture-specific subsystems.
- Important symbols/config: `config S390` selects a very large set of generic kernel capabilities; processor choice is `MARCH_Z10` through `MARCH_Z17` with separate `TUNE_*`; notable support toggles include `ARCH_SUPPORTS_KEXEC*`, `RANDOMIZE_BASE`, `KERNEL_IMAGE_BASE`, `NUMA`, `EXPOLINE`, and `S390_GUEST`.
- Dependencies: tightly coupled to compiler capability tests (`cc-option`, GCC/Clang version guards), feature submenus, and external Kconfig files (`livepatch`, `hz`, `kvm`).
- Integration/risk/study notes: this file defines the architecture contract with generic kernel code; compiler-version predicates are nontrivial and affect codegen features like stack protector, asm operands, and expolines.
