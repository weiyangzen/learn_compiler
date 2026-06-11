# Research: sources/bpf-next/arch/sparc/lib/NGcopy_from_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGcopy_from_user.S`
Wrapper over `NGmemcpy.S` for Niagara user loads. Important overrides are `LOAD(... ASI_AIUS ...)`, `LOAD_TWIN(... ASI_BLK_INIT_QUAD_LDD_AIUS ...)`, `EX_RETVAL(%g0)`, and the `%asi` checking `PREAMBLE`. Integration note: unlike later VIS-based templates, this family uses integer/twin-load logic instead of FP exception-label pairs.
