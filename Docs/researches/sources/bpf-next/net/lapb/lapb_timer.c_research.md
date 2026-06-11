# Research: sources/bpf-next/net/lapb/lapb_timer.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/lapb_timer.c`
Implements LAPB T1/T2 timer lifecycle and expiry handlers, driving retransmission, disconnect timeout, DCE idle behavior, and delayed acknowledgement responses. Key symbols are `lapb_start/stop_t1timer`, `lapb_start/stop_t2timer`, `lapb_t1timer_expiry`, and `lapb_t2timer_expiry`; dependencies are the LAPB state machine, lock protection, and jiffies-based timers. Integration role is reliability and pacing; risk/study focus is the restart pattern (`lapb_start_t1timer` from inside expiry) plus the manual `*_running` flags layered on top of kernel timer state.
