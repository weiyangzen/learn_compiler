# Research: sources/bpf-next/arch/x86/kernel/cpu/topology_amd.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/topology_amd.c`
- Purpose: AMD/Hygon-specific topology parsing and fixups across modern and legacy CPUID/MSR sources.
- Important symbols: `parse_8000_0008()`, `parse_8000_001e()`, `parse_fam10h_node_id()`, `topoext_fixup()`, `cpu_parse_topology_amd()`, `cpu_topology_fixup_amd()`.
- Dependencies/integration: merges XTOPOLOGY leaves, `TOPOEXT`, family/model quirks, node-ID MSR data, and cache-ID setup into the generic topology scan flow.
- Risks/study notes: several paths are heuristic because older AMD/Hygon topology encoding is incomplete or firmware-disabled; Hygon has a hardcoded special case for early models; node/package/die relationships are not uniformly derivable across families.
