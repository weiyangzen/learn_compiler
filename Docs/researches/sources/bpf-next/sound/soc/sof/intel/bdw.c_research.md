# Research: sources/bpf-next/sound/soc/sof/intel/bdw.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/bdw.c`
- Purpose: Broadwell-specific ACPI platform driver with its own MMIO mapping, power sequencing, IPC handling, DAI table, and `snd_sof_dsp_ops`.
- Important symbols: `bdw_set_dsp_D0()` performs the main platform bring-up sequence; IRQ/mailbox helpers (`bdw_irq_handler`, `bdw_irq_thread`, `bdw_send_msg`); `sof_bdw_ops`; `bdw_chip_info`; ACPI descriptor `sof_acpi_broadwell_desc`; module driver `snd_sof_acpi_intel_bdw_driver`.
- Dependencies: uses generic SOF block/mailbox helpers, Xtensa arch ops, ACPI machine tables, and platform resources for LPE and PCI config windows.
- Integration role: unlike later HDA-common platforms, Broadwell is mostly self-contained: probe maps resources, requests IRQ, sets DMA mask, and hands a custom ops table to the generic SOF ACPI probe.
- Risks/study notes: power sequencing is register-heavy and timing-sensitive; Broadwell IPC is separate from later HDA common IPC code; probe uses direct `devm_ioremap` from platform resources, so resource indices in the descriptor are part of the platform contract.
