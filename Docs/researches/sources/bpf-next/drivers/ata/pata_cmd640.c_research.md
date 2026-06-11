# Research: sources/bpf-next/drivers/ata/pata_cmd640.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cmd640.c`
- Purpose/integration: PCI-only CMD640 PATA driver using libata SFF PIO paths; it explicitly avoids the controller’s risky FIFO/prefetch behavior and handles the shared-timing secondary channel in software.
- Key symbols/config: `struct cmd640_reg` tracks the last-selected secondary device and cached `DRWTIM23` values; `cmd640_set_piomode()` computes timings with `ata_timing_compute()` and writes primary timings directly while caching secondary timings; `cmd640_qc_issue()` reloads secondary timing on device switches; `cmd640_hardware_init()` disables FIFO-like features and sets conservative burst/cycle registers.
- Risks/study notes: only PIO is supported; channel 1 timing state is mutable at command-issue time, so unexpected parallelism would be hazardous; IRQ presence is read from PCI config space rather than a normal ATA status register.
