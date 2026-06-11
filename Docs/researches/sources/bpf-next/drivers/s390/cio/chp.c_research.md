# Research: sources/bpf-next/drivers/s390/cio/chp.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chp.c`
Purpose: channel-path object lifecycle, sysfs exposure, measurement attributes, configure/deconfigure workqueue, and CRW-driven channel-path state changes.

- Important symbols: `struct channel_path` instances are created by `chp_new()`; `chp_get_sch_opm()` derives a subchannel’s operational mask from CHP registration state; `chp_update_desc()` refreshes CHSC-provided descriptors and measurement chars; `chp_cfg_schedule()` queues SCLP configure/deconfigure tasks processed by `cfg_func()`.
- Sysfs/config: attributes include `status`, `configure`, `type`, `cmg`, `shared`, `chid`, `chid_external`, `esc`, `speed_bps`; binary attrs expose measurement blocks and utilization string; `measurement_groups` are attached only when CSS measurement is enabled.
- Dependencies: SCLP (`sclp_chp_read_info`, `sclp_chp_configure`, `sclp_chp_deconfigure`), CHSC helpers (`chsc_determine_fmt*`, `chsc_get_channel_measurement_chars`, `chsc_chp_online/offline/vary`), CSS iteration/work synchronization.
- Integration role: central CHP registry used by subchannel path-mask logic, SEI/CRW handling, and sysfs control of path vary/configure operations.
- Risks: several global maps/cache structures (`chp_cfg_task`, `chp_info`, `chp_info_expires`) rely on correct locking and refresh; `cfg_wait_idle()` can be interrupted; `chpid_to_chp()` assumes a CSS entry exists.
- Study notes: separate “logical online/offline” (`state`) from “configured/standby/reserved” status in SCLP info.
