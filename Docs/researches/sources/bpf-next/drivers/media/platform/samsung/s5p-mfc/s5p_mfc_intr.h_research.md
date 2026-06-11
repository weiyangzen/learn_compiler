# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_intr.h`
Header declaring the interrupt wait/reset helpers and including `s5p_mfc_common.h` for context/device types. It is the small synchronization API shared by encoder/decoder/core code. Study note: all interrupt completion semantics funnel through these four functions.
