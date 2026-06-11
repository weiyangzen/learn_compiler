# Research: sources/bpf-next/drivers/input/misc/rotary_encoder.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/rotary_encoder.c`
Generic GPIO rotary encoder driver supporting gray or binary encoding, relative or absolute axis reporting, rollover, and 1/2/4 steps-per-period decoding strategies. Important pieces are `struct rotary_encoder`, `rotary_encoder_get_state()`, three IRQ handlers for full/half/quarter-period decoding, and property parsing for `rotary-encoder,*` plus `linux,axis`. It depends on GPIO descriptors, threaded IRQs, device properties / DT, and PM wakeup hooks. Integration role is reusable GPIO-decoder infrastructure; analysis should focus on the state machines and the `steps_per_period >> (ndescs - 2)` selection logic, since invalid property combinations are rejected there.
