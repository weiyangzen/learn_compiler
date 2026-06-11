# Research: sources/bpf-next/arch/powerpc/perf/hv-24x7-catalog.h

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-24x7-catalog.h`
Purpose: structure definitions for parsing the hypervisor 24x7 performance-event catalog binary format.

Important symbols/configuration: `HV_24X7_CATALOG_MAGIC` identifies page 0; `struct hv_24x7_catalog_page_0` describes page-granular offsets/lengths/counts for schema, event, group, and formula sections; `struct hv_24x7_event_data` describes one variable-length event record, including domain, group record offsets, flags, and trailing name/description blobs.

Dependencies/integration: uses packed big-endian fields and is meant for consumers of the 24x7 catalog format, likely paired with HV PMU code not shown here.

Risks: all lengths/offsets are external-data-driven and big-endian, so users must validate bounds/alignment before dereferencing `remainder[]`; comments note uncertain semantics for `version`, indicating spec interpretation may be incomplete.

Study notes: this is a binary schema header, not executable logic. The critical detail is that many offsets are page- or byte-based and not self-describing beyond comments.
