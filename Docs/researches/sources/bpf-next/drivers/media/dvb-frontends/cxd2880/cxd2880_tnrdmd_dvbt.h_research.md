# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.h`
Header for DVB-T tune control. It defines `struct cxd2880_dvbt_tune_param` and exposes tune/sleep/lock-check entry points. Integration role is simple: it is the mode-specific frontend used by higher layers once the common core exists. Study note: tune is explicitly split into stage 1 and stage 2, matching the hardware’s two-phase tune process.
