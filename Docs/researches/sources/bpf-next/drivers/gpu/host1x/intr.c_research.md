# Research: sources/bpf-next/drivers/gpu/host1x/intr.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/intr.c`
Manages higher-level syncpoint fence queues and IRQ registration: ordered insertion by threshold, hardware threshold reprogramming, removal, interrupt-driven fence signaling, and init/start/stop orchestration. Dependencies are `fence.h`, `intr_hw.c` ops, syncpoints, clocks, and the driver core. Integration role: software policy layer above raw interrupt status registers. Risks/study notes: list ordering determines which threshold is programmed into hardware; every fence operation must preserve that invariant.
