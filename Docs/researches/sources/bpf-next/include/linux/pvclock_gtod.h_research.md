# Research: sources/bpf-next/include/linux/pvclock_gtod.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pvclock_gtod.h`
Purpose: notifier API for host-to-guest time synchronization updates. It declares `pvclock_gtod_register_notifier()` and `_unregister_notifier()` and documents that notifier `action` indicates whether time was stepped. Integration is timekeeping/virtualization glue; risk is that callbacks must interpret stepped vs non-stepped updates correctly.
