# Research: sources/bpf-next/drivers/rtc/interface.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/interface.c`
- Purpose: core RTC class interface layer. It wraps `rtc_class_ops`, enforces locking/range checks, manages software timerqueue/alarm emulation, and exports the subsystem-facing APIs such as `rtc_read_time`, `rtc_set_time`, `rtc_set_alarm`, `rtc_update_irq_enable`, and timer helpers.
- Important symbols: `rtc_add_offset`/`rtc_subtract_offset` implement expanded-range offset handling; `rtc_valid_range` enforces `range_min/range_max`, `start_secs`, `set_start_time`; `__rtc_read_time`/`__rtc_set_alarm` are the raw locked helpers; `rtc_timer_enqueue`, `rtc_timer_remove`, `rtc_timer_do_work` maintain `rtc->timerqueue`; `rtc_handle_legacy_irq`, `rtc_aie_update_irq`, `rtc_uie_update_irq`, `rtc_pie_update_irq` bridge timer events to legacy RTC IRQ semantics.
- Dependencies/config: heavily depends on `struct rtc_device` fields from `<linux/rtc.h>`, workqueues, hrtimers, timerqueue, PM wake helpers, and tracepoints from `trace/events/rtc.h`. `CONFIG_RTC_INTF_DEV_UIE_EMUL` changes UIE behavior by falling back to emulation.
- Integration role: sits between generic RTC consumers and chip drivers’ `rtc->ops`. Hardware drivers typically only implement `read_time`, `set_time`, `read_alarm`, `set_alarm`, `alarm_irq_enable`, optional offset ops; this file adds policy, serialization, emulation, and exported symbols.
- Risks/study notes: many paths mutate alarm/time values in place via offset conversion; callers must expect normalized values. `rtc_read_alarm()` here returns the software `aie_timer` state, while `__rtc_read_alarm()` reconstructs hardware alarms with missing fields, so call site intent matters. Alarm programming has explicit race windows around “next second” deadlines and compensates by returning `-ETIME`.
