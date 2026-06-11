# Research: sources/bpf-next/net/lapb/lapb_out.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/lapb_out.c`
Implements transmit-side helpers: building I-frames, window-based dequeue/requeue in `lapb_kick`, final address/control encapsulation in `lapb_transmit_buffer`, link establishment, and simple acknowledgement/control responses. Important symbols are `lapb_send_iframe`, `lapb_kick`, `lapb_transmit_buffer`, `lapb_establish_data_link`, `lapb_enquiry_response`, `lapb_timeout_response`, and ack bookkeeping helpers. Integration role is moving queued payloads onto the wire according to LAPB window/state rules; study note is that ownership and cloning behavior in `lapb_kick` matters, since originals go to `ack_queue` while clones are transmitted.
