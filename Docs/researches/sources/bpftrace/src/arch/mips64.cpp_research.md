# Research: sources/bpftrace/src/arch/mips64.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/mips64.cpp`
Purpose: MIPS64 specialization. Important symbols: `__TARGET_ARCH_mips`, conventional and raw `regs[N]` mappings, special CP0/HI/LO registers, argument stack offset `8`, return register `v0`, PC `cp0_epc`. Dependencies/integration: register translation for probes on MIPS64. Risks/study notes: multiple aliases like `fp` and `fp/s8` share offsets; watchpoints unsupported here too.
