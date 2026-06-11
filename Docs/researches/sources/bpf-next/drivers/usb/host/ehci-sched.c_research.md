# Research: sources/bpf-next/drivers/usb/host/ehci-sched.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-sched.c`
- Purpose/key symbols: Periodic scheduler for interrupt and isochronous traffic, including periodic shadow/hardware list maintenance, TT bandwidth accounting (`find_tt`, `reserve_release_*_bandwidth`, `compute_tt_budget`), interrupt QH scheduling/linking, and full ITD/SITD allocation/scheduling/completion pipelines. `iso_stream_schedule()` is the key planner for ISO timing, while `scan_intr()` and `scan_isoc()` reclaim completed periodic work.
- Dependencies/integration/risks: Built directly on `ehci.h` types plus USB bandwidth/time helpers, TT state, and periodic hrtimer events for delayed unlink and descriptor freeing. Risks are algorithmic complexity, many schedule invariants (`phase`, `bw_phase`, masks, wrap handling), and dual scheduler implementations depending on `CONFIG_USB_EHCI_TT_NEWSCHED`.
