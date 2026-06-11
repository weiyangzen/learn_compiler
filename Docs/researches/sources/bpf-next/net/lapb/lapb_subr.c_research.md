# Research: sources/bpf-next/net/lapb/lapb_subr.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/lapb_subr.c`
Contains shared LAPB utilities for queue cleanup, acknowledgement advancement, retransmit requeueing, `N(R)` validation, frame decoding, supervisory/unnumbered control frame construction, and FRMR emission. Important symbols are `lapb_decode`, `lapb_send_control`, `lapb_transmit_frmr`, `lapb_frames_acked`, and `lapb_validate_nr`; dependencies are LAPB mode bits (`EXTENDED`, `MLP`, `DCE`) and `sk_buff` header manipulation. Integration role is low-level protocol framing logic used by both RX and TX state machines; the main study point is exact control-byte encoding/decoding, since off-by-one or wrong PF/NS/NR handling would cascade through the whole stack.
