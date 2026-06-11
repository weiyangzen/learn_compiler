# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.h`
Purpose: small public header exposing DMUB ABM create/destroy entry points. Its main dependency is on `abm.h` and `dce_abm.h`, meaning callers only need the abstract `struct abm *` while construction still requires register metadata for `dce_abm`. Integration role: constructor boundary for resource code when DMCUB-backed ABM is available. Study note: the actual operational API is not here; it is reached through the `abm_funcs` vtable installed at creation.
