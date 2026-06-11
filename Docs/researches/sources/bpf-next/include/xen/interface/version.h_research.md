# Research: sources/bpf-next/include/xen/interface/version.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/version.h`
- Purpose: Xen version/query hypercall ABI.
- Important symbols: `XENVER_*` selectors, structs for `xen_extraversion`, `xen_compile_info`, `xen_capabilities_info`, `xen_changeset_info`, `xen_platform_parameters`, `xen_feature_info`, `xen_commandline`, `xen_build_id`.
- Dependencies/integration: includes `features.h` via this header, so feature submaps are defined alongside the query struct.
- Risks: `XENVER_version` is unusual because success is returned as major:minor rather than zero. `xen_build_id` uses a flexible buffer and caller-supplied length.
- Study notes: this header is query-only, but still ABI-critical because buffer sizes are fixed.
