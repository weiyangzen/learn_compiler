# Research: sources/bpf-next/drivers/gpu/host1x/hw/intr_hw.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/intr_hw.c`
Implements the hardware interrupt backend: threshold ISR, grouped-status traversal, disable/ack logic, host-sync initialization, per-syncpoint threshold programming, and op-table export. Dependencies are sync register macros selected by `HOST1X_HW` and generic interrupt completion code in `intr.c`. Integration role: low-level interrupt control behind `host1x_intr_ops`. Risks/study notes: 32-bit vs 64-bit register walking differs by SoC, especially Tegra186/194 misalignment handling.
