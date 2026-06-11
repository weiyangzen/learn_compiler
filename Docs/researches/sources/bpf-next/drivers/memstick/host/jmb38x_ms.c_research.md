# Research: sources/bpf-next/drivers/memstick/host/jmb38x_ms.c

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/memstick/host/jmb38x_ms.c`
- Purpose: PCI host driver for JMicron JMB38x MemoryStick readers; translates memstick requests into controller MMIO commands with IRQ-driven completion.
- Key symbols/deps/integration: controller register map/constants, per-slot host state (`struct jmb38x_ms_host`), FIFO/PIO and DMA helpers, command engine (`jmb38x_ms_issue_cmd`, `jmb38x_ms_complete_cmd`), ISR/tasklet submission, interface switching, and PCI probe/remove/PM paths; integrates as a `memstick_host` provider with PAR4/PAR8 capability bits.
- Risks/study notes: DMA path assumes exactly one mapped SG entry; raw `unsigned int *` accesses and manual FIFO packing make alignment/endian assumptions explicit; interrupt/tasklet/timer interaction is performance-oriented but makes teardown/error cases the main areas to audit.
