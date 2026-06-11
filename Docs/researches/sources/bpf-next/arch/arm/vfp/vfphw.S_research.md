# Research: sources/bpf-next/arch/arm/vfp/vfphw.S

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfphw.S`
- Low-level assembly for saving/restoring VFP hardware state and reading/writing scalar and double registers via jump-table dispatch.
- Key entry points are `vfp_load_state`, `vfp_save_state`, `vfp_get_float/put_float`, and `vfp_get_double/put_double`. Integration is foundational for lazy context switching and software emulation; risks are register indexing, VFPv2/VFPv3 split handling, and preserving extra exception state (`FPINST`, `FPINST2`) only when required.
