# Research: sources/bpf-next/net/lapb/lapb_in.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/lapb_in.c`
Implements the receive-side state machine for LAPB states 0 through 4, dispatching decoded frames to per-state handlers and driving transitions, acknowledgements, FRMR generation, and upper-layer data indication. Important symbols are `lapb_state{0,1,2,3,4}_machine` and `lapb_data_input`; it depends on `lapb_decode`, transmit helpers, timer helpers, queue management, and callback hooks from the rest of the LAPB subsystem. Integration role is protocol correctness under incoming traffic; study the extended-vs-standard mode branches, treatment of `NET_RX_DROP` from upper layers as implicit loss, and FRMR/recovery paths because these are the most error-prone behavioral corners.
