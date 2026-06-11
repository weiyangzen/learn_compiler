# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.h`
Small PM API header exporting init/finalize, gate-clock, and power-state helpers. It is the dependency boundary between core/hardware code and the PM implementation. Study note: every low-level backend assumes these helpers are safe to call around register access.
