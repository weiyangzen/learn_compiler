# Research: sources/bpf-next/drivers/acpi/pptt.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pptt.c`
Purpose: Parses ACPI PPTT to refine CPU/cache topology, cache properties, heterogeneity tags, and CPU grouping.

Important symbols/configuration:
- Low-level fetch helpers validate relative offsets before casting to processor/cache subtables.
- Core search routines: `acpi_find_processor_node()`, `acpi_find_cache_level()`, `acpi_find_cache_node()`, `acpi_count_levels()`.
- Cached table accessor `acpi_get_pptt()` lazily maps the PPTT once and keeps it for runtime/hotplug use.

Dependencies/integration:
- Consumes ACPI PPTT structures and CPU UIDs via `acpi_get_cpu_uid()`.
- Updates generic cacheinfo via `cache_setup_acpi()`.
- Exposes topology IDs for package/cluster/heterogeneous grouping and cache-id to level/cpumask mapping.

Risks:
- Table parsing is defensive but still assumes structural consistency in several pointer walks.
- Duplicate cache nodes at same level/type only warn; uniqueness may remain ambiguous.
- Some topology semantics depend on table revision: leaf-node detection differs for revision 1 vs newer, cache ID support requires rev 3.
- The code notes limited support for instruction/data-only caches when no other source populated cache type.

Study notes:
- PPTT is modeled as an inverted tree; searches commonly walk parent pointers upward from leaf CPUs.
- `update_cache_properties()` only overwrites fields whose validity bits are set.
- Package/cluster/topology ID APIs often return either ACPI processor IDs or synthetic table offsets depending on validity flags.
