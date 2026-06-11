# Research: sources/bpf-next/drivers/dma/amd/ptdma/ptdma-debugfs.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-debugfs.c`
- Purpose: debugfs reporting for both PTDMA and AE4DMA; it emits device info, aggregate stats, and per-queue stats directories/files.
- Dependencies/integration: consumes `pt_device`, `pt_cmd_queue`, and AE4 queue wrappers; `ptdma_debugfs_setup()` is called after DMAengine registration by both PTDMA and AE4 paths. Risks/study notes: output is read-only operational telemetry, but it reads live MMIO/register-backed counters without locking, so snapshots can race active hardware.
