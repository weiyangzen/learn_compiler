# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/pm.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/pm.h`
- Public PM interface for CW1200, with `struct cw1200_pm_state` and the WoW/awake APIs.
- Under `CONFIG_PM`, exports init/deinit, suspend/resume, suspend-check, and stay-awake helpers; otherwise only stub helpers remain.
- Integration role: included by the core, STA, queue GC, and transport suspend paths.
- Study note: `cw1200_pm_stay_awake()` is used as a coordination hint by non-PM code such as queue GC and scans.
