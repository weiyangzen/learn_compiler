# Research: sources/bpf-next/sound/parisc/harmony.h

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/parisc/harmony.h`
Purpose: local hardware/driver definitions shared by `harmony.c`.

Important symbols/configuration: `struct snd_harmony` stores register base, DMA state, PCM substreams, mixer/stream status, stats, and two spinlocks. `struct harmony_buffer` tracks DMA ring position. Constants define MMIO offsets, register bitfields, gain-field layouts, supported sample-rate encodings, and buffer sizing (`BUF_SIZE = PAGE_SIZE`, `MAX_BUFS = 16`).

Dependencies/integration: consumed directly by the Harmony driver. The rate constants line up with `snd_harmony_rates`/`rate_bits` in `harmony.c`, and gain-field constants drive the mixer control packing/unpacking logic.

Risks: buffer geometry is rigid and encoded in macros, so any ABI/behavior change requires coordinated edits in both hardware structs and PCM capability tables.

Study notes: this header is effectively the Harmony register manual distilled into C macros. Understanding the `HARMONY_GAIN_*` bit layout makes the mixer code much easier to read.
