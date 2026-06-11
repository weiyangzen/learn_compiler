# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci1723.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1723.c`
- PCI-1723 driver providing 8-channel 16-bit AO and 16-channel grouped DIO. Important symbols are the AO control/sync/range/calibration-related register macros, `pci1723_dio_insn_config()` which configures direction by low/high byte groups, and `pci1723_auto_attach()` which force-initializes AO range/value state.
- It integrates as two subdevices under PCI auto-attach, using BAR2 and Comedi readback buffers. Risks: startup reprograms all AO channels to synchronous +/-10 V midscale then returns to async mode, so it does not preserve hardware state; TODOs in comments confirm missing milliamp ranges, startup state probing, and calibration support.
