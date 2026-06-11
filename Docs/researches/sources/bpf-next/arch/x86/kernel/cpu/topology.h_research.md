# Research: sources/bpf-next/arch/x86/kernel/cpu/topology.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/topology.h`
- Purpose: shared declarations/helpers for topology parsing.
- Important symbols: `struct topo_scan`, parser entry points, helpers `topo_shift_apicid()`, `topo_relative_domain_id()`, `topo_domain_mask()`, `topology_update_dom()`.
- Dependencies/integration: consumed by generic and AMD-specific topology parsers and relies on global `x86_topo_system` shift/size arrays.
- Risks/study notes: helpers assume domain shift tables are already initialized correctly; `topology_update_dom()` is intentionally non-propagating for CPUID fixups.
