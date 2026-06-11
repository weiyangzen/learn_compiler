# Research: sources/bpf-next/include/net/lapb.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/lapb.h`
Internal LAPB protocol header defining frame/control constants, link states, defaults/timers, decoded frame struct, control block (`lapb_cb`), and cross-file function prototypes for input/output/subroutines/timers. Dependencies are the public LAPB UAPI plus skbuff/timer/refcount support, and integration role is the central state-machine contract for LAPB over devices. Risks are classic protocol-state issues: many magic control values, timer-driven retransmission/state transitions, and queue ownership under a single spinlock/refcounted control block; study `lapb_cb` fields (`vs/vr/va`, conditions, queues, timers) before reading state-machine code.
