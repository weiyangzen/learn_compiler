# Research: sources/bpf-next/arch/powerpc/sysdev/ipic.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/ipic.c`
- Purpose: full IPIC interrupt-controller implementation for Freescale systems, including source metadata, irq chips, DT domain setup, priority programming, MCP/error status access, and suspend/resume state save.
- Key symbols/config: large `ipic_info[]` source map, `ipic_{mask,unmask,ack}_irq`, `ipic_set_irq_type()`, `ipic_init()`, `ipic_get_irq()`, default-priority helpers, and syscore suspend/resume hooks.
- Dependencies/integration/risks: depends on MMIO register map from `asm/ipic.h`, irqdomain, DT resource lookup, and `fsl_deep_sleep()`; visible design centers on a singleton `primary_ipic`, only external IRQs support edge triggering, and the static source table is a critical ABI-like map worth studying before changing routing or numbering.
