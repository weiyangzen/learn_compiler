# Research: sources/bpf-next/drivers/s390/cio/css.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/css.c`
Purpose: channel-subsystem bus implementation, subchannel discovery/registration, slow-path evaluation, CSS device setup, DMA pool support, and CRW-driven subchannel reevaluation.

- Important symbols: `for_each_subchannel_staged()` efficiently visits registered and unknown subchannels; `css_alloc_subchannel()` / `css_register_subchannel()` construct `struct subchannel`; slow-path machinery uses `slow_subchannel_set`, `slow_path_work`, `css_schedule_eval*()`, and `css_complete_work()`.
- CSS objects: `setup_css()` registers `cssX` devices, optional `real_cssid`, `rescan`, and `cm_enable`; also creates a per-CSS pseudo subchannel named `defunct` for orphaned devices.
- Dependencies: CHSC initialization/characteristics, CRW registration, device core bus registration, idset helpers, DMA coherent pool helpers, reboot notifier, I/O subchannel driver init.
- Integration role: root orchestration layer beneath subchannel devices and the ccw bus; all later I/O device handling hangs off this bus.
- Risks: `css_by_id()` and `for_each_css` are hardcoded for a single CSS in this subset; evaluation decisions split between fast interrupt context and deferred work; pseudo subchannel ownership changes matter for orphan handling.
- Study notes: `css_process_crw()` only updates SSD info immediately for `CRW_ERC_PMOD`; otherwise it schedules general subchannel evaluation.
