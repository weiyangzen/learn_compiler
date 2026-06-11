# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.h`
Header for DVB-T2 mode control. It defines `enum cxd2880_tnrdmd_dvbt2_tune_info`, `struct cxd2880_dvbt2_tune_param`, the auto-PLP sentinel `CXD2880_DVBT2_TUNE_PARAM_PLPID_AUTO`, and exported tune/monitor-control helpers. Integration role is mode API definition. Study note: `tune_info` is present in the parameter struct but not updated in the visible implementation, so higher layers likely need additional paths to surface PLP validity issues.
