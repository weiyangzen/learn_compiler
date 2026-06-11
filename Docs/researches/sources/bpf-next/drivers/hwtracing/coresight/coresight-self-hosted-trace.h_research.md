# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-self-hosted-trace.h

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-self-hosted-trace.h`
- Purpose: tiny wrapper for Arm self-hosted trace control register access.
- Important symbols: `read_trfcr()` and `write_trfcr()` operating on `SYS_TRFCR_EL1`, with `isb()` after writes.
- Dependencies: `<asm/sysreg.h>` and the architecture-defined `SYS_TRFCR_EL1` encoding.
- Integration role: gives ETM/ETE code a consistent place to read/write TRFCR without open-coding sysreg access and barriers.
- Risks: no feature probing here; callers must ensure the CPU implements the relevant self-hosted trace feature.
- Study notes: the post-write `isb()` is the only behavioral detail here and is likely required for architecturally visible effect.
