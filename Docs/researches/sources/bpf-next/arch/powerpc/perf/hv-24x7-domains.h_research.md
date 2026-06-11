# Research: sources/bpf-next/arch/powerpc/perf/hv-24x7-domains.h

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-24x7-domains.h`
Purpose: declarative domain list for hypervisor 24x7 events.

Important symbols/configuration: repeated `DOMAIN(name, num, index_kind, is_physical)` entries define the supported domains and their numbering: physical chip/core plus several VCPU home/remote domains.

Dependencies/integration: intended for macro re-expansion by another compilation unit to generate enums, tables, or sysfs metadata.

Risks: this file is purely data-driven, so correctness depends on consumers using the same numbering and assumptions that catalog and hcall domains match.

Study notes: the important part is the macro contract, not the entries themselves. It is an X-macro source file.
