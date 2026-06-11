# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-bus.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-bus.c`
Implements the low-level firmware message bus over PCIe ring buffers: bus setup, diagnostics, integrity checks, enqueue (`saa7164_bus_set`) and dequeue/peek (`saa7164_bus_get`) with wraparound handling and endian conversion. Important symbols are `tmComResBusInfo`, `saa7164_bus_setup()`, `saa7164_bus_verify()`, `saa7164_bus_set()`, and `saa7164_bus_get()`; it depends on descriptor-derived BAR offsets, MMIO copy helpers, and the command layer that supplies `tmComResInfo` messages. Risks/study notes: correctness hinges on ring-position arithmetic, wrapped-copy cases are subtle, bus corruption triggers `BUG()`, and locking is per-bus so higher layers must still manage request/response matching.
