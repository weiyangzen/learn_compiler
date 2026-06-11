# Research: sources/bpf-next/drivers/misc/mei/hw-txe.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hw-txe.h`
Purpose: declarations and private state for the TXE transport backend.

Important symbols/configuration:
- Flattened interrupt bits `TXE_INTR_*`.
- `struct mei_txe_hw` stores BAR pointers, aliveness/readiness state, synthetic slot count, aliveness wait queue, and flattened interrupt causes.
- Exposes `mei_txe_dev_init()`, IRQ handlers, and `mei_txe_aliveness_set_sync()`.

Dependencies:
- Includes `hw.h` and `hw-txe-regs.h`.

Integration role:
- Hardware-private state definition paired with `hw-txe.c`.

Risks:
- `intr_cause` combines different hardware interrupt domains into a shared bitmask; bit assignment stability matters.

Study notes:
- `to_txe_hw(dev)` mirrors the ME backend pattern of appending hardware-private storage after `struct mei_device`.
