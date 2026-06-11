# Research: sources/bpf-next/sound/ppc/tumbler_volume.h

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/ppc/tumbler_volume.h`
Purpose: lookup tables mapping user-visible mixer indices to TAS codec register encodings.

- Important symbols: `master_volume_table[]`, `mixer_volume_table[]`, `treble_volume_table[]`, `bass_volume_table[]`, plus Snapper-specific bass/treble tables.
- Integration role: `tumbler.c` clamps ALSA integer values against `ARRAY_SIZE(...)` and uses these tables to pack 1-byte or 3-byte codec register payloads.
- ABI/tooling relevance: the tables define the effective gain curve and user control granularity; comments document intended dB ranges and 0.5 dB steps.
- Risks: no named enum-to-dB abstraction exists here, so table ordering is the API contract; mismatched table size assumptions in callers would silently change control ranges.
- Study notes: compare `master_volume_table` vs `mixer_volume_table`; both represent gain ramps but target different codec registers and packing widths.
