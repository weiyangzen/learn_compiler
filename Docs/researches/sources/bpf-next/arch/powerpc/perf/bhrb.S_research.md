# Research: sources/bpf-next/arch/powerpc/perf/bhrb.S

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/bhrb.S`
Purpose: assembly helper to read Branch History Rolling Buffer entries.

Important symbols/configuration: `_GLOBAL(read_bhrb)` bounds-checks entry index `r3`, indexes into `bhrb_table`, then branches into a jump table; `MFBHRB_TABLE{1,2,4,8,16,32}` macros expand 32 `PPC_MFBHRBE(R3,n); blr` stubs; invalid indices return `0`.

Dependencies/integration: consumed by higher-level perf code (`core-book3s.c`) to read raw BHRB entries one at a time. Assumes POWER8-style 32-entry implementation despite instruction support for more.

Risks: the helper hardcodes 32 entries and returns zero as a terminal/invalid marker, so callers must interpret zero carefully; any hardware with more entries would need table growth.

Study notes: this is a dispatch-table micro-optimization to avoid a switch or loop around an immediate-only instruction form.
