# Research: sources/bpf-next/arch/mips/include/asm/cpufeature.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/cpufeature.h`
- Purpose: small module-loader-facing wrapper for exported CPU hwcap bits rather than raw `cpu_has_*` internals.
- Important symbols/config: `MAX_CPU_FEATURES`, `cpu_feature(x)` mapping to `ilog2(HWCAP_x)`, `cpu_have_feature()` reading global `elf_hwcap`.
- Dependencies/integration/risk: depends on userspace-visible `uapi/asm/hwcap.h` and `asm/elf.h`. Integration role is module CPU feature matching; risk is that this follows ELF hwcap publication, not every internal kernel feature bit.
