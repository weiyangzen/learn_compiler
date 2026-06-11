# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.h

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xcc/adf_dh895xcc_hw_data.h`
- Purpose: hardware constants and prototypes for DH895xCC PF support.
- Important symbols/configuration: BAR IDs, fuse masks/shifts, engine/accelerator counts, VF2PF interrupt bit helpers, AE-to-function mapping register counts, fixed AE frequency, and firmware filenames `qat_895xcc.bin` / `qat_895xcc_mmp.bin`.
- Integration role: shared constant source for PF probe/hardware-data setup.
- Study notes: the interrupt mask macros split VF bits across lower and upper error registers, matching the helper logic in `.c`.
