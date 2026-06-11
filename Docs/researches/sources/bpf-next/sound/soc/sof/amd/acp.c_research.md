# Research: sources/bpf-next/sound/soc/sof/amd/acp.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp.c`
- Purpose: core AMD ACP hardware control: init/reset/power, DMA descriptors, SHA/PSP flow, IRQ routing, SoundWire wake handling, suspend/resume, probe/remove.
- Important symbols: module param `enable_fw_debug`; quirk table `acp_sof_quirk_table`; DMA/SHA helpers; `amd_sof_acp_{probe,remove,suspend,resume}`; `acp_irq_handler/thread`.
- Dependencies: PCI, DMI quirks, SoundWire AMD APIs, SOF core hooks, ACP register constants, scratch/DMA descriptor structs.
- Integration role: establishes MMIO mapping, IRQs, mailbox region layout, dmic platform device, optional SoundWire context, firmware quirk filenames, and runtime PM behavior for all AMD SOF generations.
- Risks/study notes: reset path diverges for SoundWire clock-stop mode; several flows depend on `pci_rev`; probe cleanup is manual with multiple `goto` exits; scratch memcpy assumes 32-bit granularity.
