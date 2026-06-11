# Research: sources/bpf-next/include/linux/pstore_ram.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pstore_ram.h`
Purpose: platform-data definitions for ramoops/persistent RAM backend. Important symbols are `struct persistent_ram_ecc_info`, `RAMOOPS_FLAG_FTRACE_PER_CPU`, and `struct ramoops_platform_data` covering physical memory location, sizes, flags, and ECC config. Integration is platform/board configuration for pstore RAM; risk is that these fields directly shape reserved-memory layout and ECC expectations.
