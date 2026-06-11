# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/bh.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/bh.h`
- Public BH interface for the rest of the CW1200 driver.
- Exposes lifecycle (`register/unregister`), wakeup/IRQ entry points, suspend/resume hooks, TX-buffer release, and BH-thread-only power-save enablement.
- Dependency role: imported by core, PM, firmware, and STA code that need to coordinate with the worker.
- Study note: the comment on `cw1200_enable_powersave()` is important; it documents thread-context expectations.
