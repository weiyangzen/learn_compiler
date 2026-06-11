# Research: sources/bpf-next/drivers/hv/mshv_debugfs_counters.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_debugfs_counters.c`
Purpose: string tables for naming Hyper-V stats counters when rendering debugfs output.

Important symbols/configuration: defines `hv_hypervisor_counters`, `hv_lp_counters`, `hv_partition_counters`, and `hv_vp_counters` as sparse arrays indexed by hypervisor counter IDs. Many entries are architecture-conditional via `CONFIG_X86_64` / `CONFIG_ARM64`. The file is intentionally included into `mshv_debugfs.c` and guarded by `#ifndef MSHV_DEBUGFS_C`.

Dependencies/integration: tightly coupled to the `struct hv_stats_page->data[]` indexing model and to Hyper-V counter-number assignments. `ARRAY_SIZE(...)` iteration in debugfs show functions depends on the maximum designated index here.

Risks: correctness depends entirely on IDs staying synchronized with hypervisor ABI. Placeholder names indicate reserved/unknown slots still exposed numerically. Because arrays are mutable `char *` rather than `const char *`, accidental writes are theoretically possible, though not shown here.

Study notes: this is pure metadata, but it encodes cross-arch ABI differences worth checking before using stats programmatically.
