# Research: sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixmap.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/os_specific/service_layers/osunixmap.c`
Purpose: Unix/Linux physical-memory mapper for ACPICA table access through `/dev/mem`.

Important symbols/configuration: `SYSTEM_MEMORY` is `/dev/mem`; `MMAP_FLAGS` varies by platform; `acpi_os_map_memory()` aligns mappings to page size and returns the requested offset into the mapping; `acpi_os_unmap_memory()` reverses that alignment.

Dependencies: `acpidump.h`, `mmap`, `open`, `close`, `sysconf`, optional `PAGE_SIZE`.

Integration role: low-level backend used by `oslinuxtbl.c` when reading RSDP/RSDT/XSDT/FADT directly from firmware memory.

Risks/study notes: requires root and `/dev/mem` access; direct physical mapping may fail on hardened systems; correct unmap depends on caller passing the original logical pointer and exact length.
