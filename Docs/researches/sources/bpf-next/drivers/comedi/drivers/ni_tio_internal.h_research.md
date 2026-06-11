# Research: sources/bpf-next/drivers/comedi/drivers/ni_tio_internal.h

Source group: `group-001211-7228363baf41`
Grouped report: `Docs/researches/groups/group-001211-7228363baf41_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_tio_internal.h`
Purpose: private register/mask/macro layer shared by `ni_tio.c` and `ni_tiocmd.c`. Important symbols/config: `NITIO_*_REG()` selectors, `GI_*` bit encoders/decoders for command/mode/input/gate/count/DMA/interrupt/status fields, `ni_tio_counting_mode_registers_present()`, and internal function declarations for bit-safe register updates, arming, and gate programming.

Integration role: this file is the bitfield contract between generic GPCT logic and board-specific callback implementations. Risks/study notes: correctness depends on these macro encodings exactly matching NI silicon; there are overlapping semantic bits across variants (`GI_M_*` vs `GI_660X_*`), so call sites must always branch by variant before using them.
