# Research: sources/bpf-next/arch/s390/pci/pci_debug.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_debug.c`
Provides zPCI debugfs and s390 debug-buffer plumbing for runtime stats and error/message logs. Key pieces are exported `pci_debug_msg_id`/`pci_debug_err_id`, `pci_perf_show()` plus write-to-enable/disable FMB collection, and per-device debugfs setup/teardown; it depends on debugfs, `asm/debug.h`, FMB structures on `zpci_dev`, and IOMMU counter accessors. Integration role is observability for PCI/FMB/IOMMU activity; risks are lock ordering around `fmb_lock` and `dom_lock`, and format-specific FMB field interpretation. Study note: the `statistics` file mixes hardware FMB data with software IOMMU counters.
