# Research: sources/bpf-next/drivers/misc/sgi-gru/gru.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/gru.h`
- Purpose: top-level architectural constants and a few user-facing GRU data structures/options.
- Important symbols: cacheline/stride constants, `GRU_GSEG_PAGESIZE`, `struct gru_chiplet_info`, `struct gru_gseg_statistics`, `GRU_OPT_MISS_*`.
- Dependencies: x86_64-only build path; non-x86_64 hard-fails.
- Integration role: shared architectural vocabulary between driver internals and userspace-facing APIs.
- Risks: architecture lock-in is explicit. Miss-handling option bits are semantically important for user/kernel fault-routing behavior.
- Study notes: `GRU_OPT_MISS_*` is the key knob later consumed by context creation and fault handling.
