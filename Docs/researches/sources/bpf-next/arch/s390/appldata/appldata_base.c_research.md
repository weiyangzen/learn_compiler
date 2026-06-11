# Research: sources/bpf-next/arch/s390/appldata/appldata_base.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/appldata_base.c`
- Purpose: shared appldata runtime: sysctl registration, periodic sampling timer, workqueue dispatch, DIAG 0xDC call wrapper, and dynamic module registration.
- Important symbols/config: `appldata_timer`, `appldata_wq`, and `appldata_ops_list` form the runtime core; `appldata_diag()` builds a parameter list and issues `appldata_asm`; sysctl handlers manage timer, interval, and per-module enable/disable state; `appldata_register_ops()` creates per-module sysctls.
- Dependencies: vtimer APIs, workqueues, sysctl/proc handlers, module refcounting, `asm/appldata.h`, and z/VM DIAG support.
- Integration/risk/study notes: module lifetime management is the main subtlety, especially around callbacks and workqueue execution; enabling/disabling collection also performs DIAG protocol actions, so failure handling matters.
