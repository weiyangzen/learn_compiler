# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.c`
Integration-layer helpers that sit above the raw `tnrdmd` core. `cxd2880_integ_init` performs two-phase initialization by calling `cxd2880_tnrdmd_init1`, polling `cxd2880_tnrdmd_check_internal_cpu_status` with a timeout, then finishing with `init2`; `cxd2880_integ_cancel` and `...check_cancellation` manipulate/read an atomic cancellation flag. This is the orchestration point for bring-up timing. Main risk is timeout sensitivity: it hardcodes a 500 ms init window and treats any unfinished internal CPU task as failure.
