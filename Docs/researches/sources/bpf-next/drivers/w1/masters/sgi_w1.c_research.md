# Research: sources/bpf-next/drivers/w1/masters/sgi_w1.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/masters/sgi_w1.c`
Purpose: platform driver for SGI ASIC one-wire support.

Important symbols/configuration: `MCR_PACK()` encodes pulse/sample timings into the controller register; `sgi_w1_wait()`, `sgi_w1_reset_bus()`, and `sgi_w1_touch_bit()` implement the two required primitives; optional platform data `dev_id` is copied into `w1_bus_master.dev_id`.

Dependencies: platform MMIO, optional platform data header `sgi-w1.h`, W1 core.

Integration role: minimal hardware-backed W1 master implementation for SGI systems.

Risks: polling loop waits indefinitely for `MCR_DONE`; no timeout/error path exists in `sgi_w1_wait()`; timing constants are hardcoded in register writes.

Study notes: like `mxc_w1.c`, this driver relies on the W1 core for higher-level protocol assembly and only provides reset/touch-bit building blocks.
