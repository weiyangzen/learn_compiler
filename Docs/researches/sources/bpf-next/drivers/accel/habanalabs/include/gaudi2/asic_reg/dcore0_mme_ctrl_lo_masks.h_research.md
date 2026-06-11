# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_masks.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_masks.h`
Purpose: bitfield/mask definitions for the `DCORE0_MME_CTRL_LO` register block.  
Important symbols/configuration: covers status/cmd fields, sync object setup, queue-manager status, EUS/PCU rate limiting, dummy data injection, power/protection knobs, interrupts, BIST, debug, and many performance/clocking controls.  
Dependencies/integration/risk/study notes: tightly coupled to `dcore0_mme_ctrl_lo_regs.h`, where register addresses live; software needs both files to perform read-modify-write safely. Main risk is writing raw values without applying these masks/shifts, especially for multi-field control registers like `CMD`, `EU`, `QM`, and PCU RL configuration.
