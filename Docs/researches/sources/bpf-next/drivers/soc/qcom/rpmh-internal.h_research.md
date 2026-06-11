# Research: sources/bpf-next/drivers/soc/qcom/rpmh-internal.h

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rpmh-internal.h`
- Purpose: internal data model and function declarations shared by RPMh controller and client implementation files.
- Important symbols/configuration: constants define TCS topology limits (`TCS_TYPE_NR`, `MAX_CMDS_PER_TCS`, `MAX_TCS_PER_TYPE`). Key structs are `tcs_group`, `rpmh_request`, `rpmh_ctrlr`, `rsc_ver`, and `rsc_drv`.
- Dependencies: `<soc/qcom/tcs.h>` for public request/command types, kernel bitmap/waitqueue primitives, and implementation files `rpmh-rsc.c`/`rpmh.c`.
- Integration role: private ABI between the transport/controller half and higher-level RPMh caching/flush logic.
- Risks: lock-order contract is documented here (`drv->lock` before `cache_lock`) and violations elsewhere would deadlock. Array sizes bound hardware assumptions.
- Study notes: comments are unusually valuable here; they explain lifetime rules for `tcs_group.req[]`, bitmap packing for sleep/wake slots, and PM-related semantics in `rsc_drv`.
