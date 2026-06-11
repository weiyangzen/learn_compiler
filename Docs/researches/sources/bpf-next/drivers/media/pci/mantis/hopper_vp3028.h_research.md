# Research: sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.h`
- Purpose: VP-3028 board ID and config declaration.
- Important symbols: `MANTIS_VP_3028_DVB_T`, `extern struct mantis_hwconfig vp3028_config`.
- Dependencies: `mantis_common.h`.
- Integration role: ties the PCI ID table to the board configuration object.
- Risks: none beyond requiring ID/config consistency.
- Study notes: small but essential for the Hopper board registration path.
