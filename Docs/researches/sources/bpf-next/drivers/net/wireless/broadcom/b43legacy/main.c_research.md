# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/main.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/main.c`
Purpose: main lifecycle/orchestration file for `b43legacy`: module registration, firmware loading, core attach/init/start/stop, interrupts, beacon/template handling, periodic maintenance, mac80211 ops, power management, and restart logic.  
Important symbols/configuration: module params (`pio`, `bad_frames_preempt`, `fwpostfix`), shared rate/channel tables, SHM/TSF helpers, interrupt top/bottom halves, firmware request/upload/initvals parsers, chip/core init and teardown, queue/work handling, interface/config/BSS/filter ops, suspend/resume, and SSB probe/remove plumbing.  
Dependencies/integration: central nexus for all submodules: debugfs, DMA/PIO, PHY/radio, LEDs, rfkill, xmit, sysfs, SSB bus, mac80211, firmware loader, hwrng, and workqueues/tasklets.  
Risks/study notes: many hardware sequences are timing/order sensitive; work is split across mutex, irq lock, tasklet, delayed work, and ieee80211 workqueue; firmware formats and revision checks are strict; beacon/template RAM handling, DMA/PIO interrupt ack, and restart-on-error paths are good study points for control flow.
