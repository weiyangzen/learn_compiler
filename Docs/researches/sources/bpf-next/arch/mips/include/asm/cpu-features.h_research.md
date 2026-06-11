# Research: sources/bpf-next/arch/mips/include/asm/cpu-features.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/cpu-features.h`
- Purpose: central feature-query layer for MIPS CPUs; turns `cpu_data[0]` probe results plus compile-time ISA target (`MIPS_ISA_REV`) into `cpu_has_*`/`cpu_guest_has_*` macros used across arch code.
- Important symbols/config: base helpers `__ase/__isa/__opt`, ISA/option combinators like `__isa_ge_or_opt`, many feature macros for TLB/cache/FPU/ASE/guest/VZ/MMID paths; behavior is conditioned by `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, `CONFIG_GENERIC_ATOMIC64`, `CONFIG_MIPS_MT_SMP`.
- Dependencies/integration/risk: depends on `cpu.h`, `cpu-info.h`, `isa-rev.h`, and boot-populated `cpu_data[]`; statement-expression macros switch on `boot_cpu_type()` for quirks. Main risk is subtle compile-time vs runtime mixing: macros intentionally rely on the kernel’s ISA target, and comments warn against using them for features that may exist on newer CPUs when building for older ISAs. Also assumes CPU0 feature superset on SMP.
