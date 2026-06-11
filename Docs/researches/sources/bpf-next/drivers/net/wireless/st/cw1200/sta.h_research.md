# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/sta.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/sta.h`
- Declares the public STA/AP/mac80211-facing API for the CW1200 core plus several internal workers and callbacks.
- Groups interfaces into mac80211 operations, WSM callbacks/events, and internal helpers like `cw1200_setup_mac()`, join/unjoin workers, filtering/listening helpers, U-APSD setup, and AP multicast/TIM work.
- Integration role: the shared declaration surface used by `main.c`, `scan.c`, `pm.c`, and other core files.
- Study note: `cw1200_cqm_bssloss_sm()` is wrapped with `bss_loss_lock`, documenting that BSS-loss state transitions are expected to be serialized.
