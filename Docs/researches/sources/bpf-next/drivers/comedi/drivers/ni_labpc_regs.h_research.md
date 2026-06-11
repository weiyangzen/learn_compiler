# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_regs.h

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_regs.h`
Purpose: Register-definition header for the Lab-PC family. It provides the symbolic ABI that the common and DMA support code program against.

Important symbols/configuration: `STAT1_*`, `CMD1_*` through `CMD6_*`, FIFO/DMA/timer clear registers, DAC register macros, `STAT2_*`, and interval-counter registers are all defined here. The file makes clear that the entire visible register map is 8-bit and that several logical functions share addresses depending on direction (`STAT1_REG`/`CMD1_REG`, etc.).

Dependencies/integration: Included by `ni_labpc_common.c` and `ni_labpc_isadma.c`. It is the authoritative hardware contract for command/status bit manipulation in the Lab-PC drivers.

Risks/study notes: Several control bits are only meaningful on Lab-PC-1200 variants, but the header itself does not enforce that; callers must gate usage on `board->is_labpc1200`. The overlap of read/write addresses is easy to misuse without keeping access direction in mind.
