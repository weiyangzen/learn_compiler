# Research: sources/bpf-next/drivers/scsi/bvme6000_scsi.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/bvme6000_scsi.c`
- Purpose: thin board-specific wrapper which instantiates the generic NCR53c700/710 SCSI core for BVME6000 hardware.
- Important symbols: `bvme6000_probe()` fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, assigns hardcoded MMIO base/IRQ/ID, and requests the interrupt; `bvme6000_device_remove()` undoes registration; module init/exit register both the platform driver and a synthetic platform device.
- Dependencies: `53c700.h` core driver APIs, BVME6000 board constants from `asm/bvme6000hw.h`, platform bus, SCSI host core.
- Integration role: this file contributes machine-specific discovery/configuration only; all normal SCSI execution is delegated to the NCR_700 core.
- Risks: heavily hardcoded platform assumptions (`MACH_IS_BVME6000`, base address, IRQ, 40 MHz clock); failure paths collapse to `-ENODEV`, losing specificity; correctness depends on the external NCR_700 core owning most resource lifetime rules.
- Study notes: the useful part here is the contract with `NCR_700_detect()` and the minimal amount of board data needed to specialize the shared core.
