# Research: sources/bpf-next/include/linux/ptp_mock.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptp_mock.h`
Purpose: optional mock PHC interface for virtual network devices. Important symbols are `mock_phc_create()`, `mock_phc_destroy()`, and `mock_phc_index()`, enabled by `CONFIG_PTP_1588_CLOCK_MOCK` and otherwise stubbed. Integration is test/virtualization-facing PHC emulation; risk is that disabled builds silently return `NULL`/`-1`.
