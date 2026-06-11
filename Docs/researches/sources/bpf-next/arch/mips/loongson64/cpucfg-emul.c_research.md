# Research: sources/bpf-next/arch/mips/loongson64/cpucfg-emul.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/cpucfg-emul.c`
Purpose: synthesizes Loongson CPUCFG feature words for older CPUs lacking native `CPUCFG`. It probes processor IDs, config registers, UCA availability, and ASE/options bits, then populates `cpuinfo_mips.loongson3_cpucfg_data[]` and sets `HWCAP_LOONGSON_CPUCFG`. Study note: this is compatibility infrastructure for userspace-visible feature discovery, so incorrect bit synthesis would leak into ABI.
