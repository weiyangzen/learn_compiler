# Research: sources/bpf-next/drivers/w1/masters/matrox_w1.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/masters/matrox_w1.c`
Purpose: PCI driver using Matrox G400 VGA DDC GPIO-like registers as a 1-wire transport.

Important symbols/configuration: `struct matrox_device`, DDC register offsets/masks, MMIO register access helpers, and W1 callbacks limited to `read_bit`/`write_bit`.

Dependencies: PCI resource 1, manual `ioremap`, Matrox-specific register protocol, W1 core.

Integration role: very thin transport layer exposing only line-level bit operations, leaving higher W1 protocol logic to the core.

Risks: hardware support is narrowly scoped to G400; uses tristate-style pins rather than true open-drain; manual resource mapping lacks devm cleanup and depends on precise BAR expectations.

Study notes: this is one of the simplest masters here: no byte/reset hardware acceleration, just GPIO-like line access.
