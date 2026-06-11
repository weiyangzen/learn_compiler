# Research: sources/bpf-next/arch/mips/include/asm/cpu.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/cpu.h`
- Purpose: master constant catalog for MIPS CPU identification and architectural capability bits.
- Important symbols/config: PRId company/implementation/revision masks and values, `enum cpu_type_enum`, ISA level flags (`MIPS_CPU_ISA_*`), option bits (`MIPS_CPU_*` on `BIT_ULL`), and ASE flags (`MIPS_ASE_*`).
- Dependencies/integration/risk: consumed by probe logic, feature macros, ELF/hwcap setup, and platform code. It is ABI-like internal infrastructure: bit positions in option/ASE masks must stay stable relative to `cpuinfo_mips.options/ases`. Risk is silent mismatch if probe code or feature macros interpret flags inconsistently.
