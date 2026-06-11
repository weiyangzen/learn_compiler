# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.c`
This is the core control engine for CXD2880 bring-up, tuning, sleep transitions, configuration persistence, GPIO/interrupt access, and TS output control. It contains many register script tables plus layered helpers: `p_init*`, `rf_init*`, `x_tune*`, `x_sleep*`, `spll_reset`, `t_power_x`, `load_cfg_mem`, and `set_cfg_mem`; public entry points include create/init, common tune stages, `sleep`, config setters, GPIO/interrupt APIs, PID filter setup, and TS pin/output control. Dependencies span the entire visible stack: `io`, common helpers, DVB-T/T2 mode-specific functions, and monitor functions for CPU status. Main risks are concentrated here: extensive magic register programming, heavy state-machine preconditions, asymmetry between single/diversity flows, and a likely bug where `need_sub_setting` is initialized but never set, so some configs may never propagate to a diversity sub-device despite the recursion hook.
