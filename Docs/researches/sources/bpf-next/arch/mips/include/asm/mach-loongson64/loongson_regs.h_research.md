# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_regs.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_regs.h`
Purpose: accessors and bit definitions for Loongson extension registers, CPUCFG, CSR, and time/IPI/mailbox CSRs. It defines `cpu_has_cfg`, `read_cpucfg`, `csr_readl/q`, `csr_writel/q`, many `LOONGSON_CFG*` bitfields, public CSR MMIO aliases, and `drdtime()`, integrating Loongson-specific ISA extensions with kernel feature probing, IPIs, mailbox bootstrapping, and timer access. Risks/study: inline `.word` encodings mean this is tightly bound to assembler and ISA details; incorrect register encoding would fail silently at a very low level.
