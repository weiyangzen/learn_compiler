# Research: sources/bpf-next/include/linux/mfd/idt8a340_reg.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/idt8a340_reg.h`
Purpose: very large register catalog for the Renesas/IDT 8A340 timing chip family, including DPLLs, GPIOs, outputs, TOD read/write paths, PWM encoders/decoders, and status blocks, with v520 alternate offsets where layout changed. Important symbols: absolute block bases (`DPLL_0`, `GPIO_0`, `OUTPUT_0`, `TOD_*`), many offset constants within blocks, sync/control bitfields, GPIO/output/TOD masks, and enums for PLL mode, manual reference selection, TOD trigger selections, and DPLL states. Dependencies/integration: consumed by low-level timing drivers that compute addresses as base+offset; no helpers are provided, so register composition is done in C code. Risks/study notes: mixed naming for base addresses versus intra-block offsets makes it easy to add the wrong level twice. The v520 compatibility layer is ad hoc (`*_V520` symbols), so driver code must branch carefully on silicon revision.
