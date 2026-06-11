# Research: sources/bpf-next/arch/mips/kernel/spram.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/spram.c`
- Purpose: probe and program instruction/data SPRAM tags on supported MIPS cores, then report configured physical address windows.
- Important symbols: `bis_c0_errctl()`, `{i,d}spram_{store,load}_tag()`, `probe_spram()`, and public `spram_config()`.
- Configuration/platform behavior: only certain CPU types enter `spram_config()`; probe logic assumes the 24K/34K/74K-style tag format documented by the local macros.
- Dependencies/integration: uses CP0 tag/errctl registers, cache ops, hazards (`ehb()`), and direct CKSEG1 memory tests for DSPRAM.
- Risks: probing rewrites SPRAM tag state and assumes Malta-specific base addresses; the tag interpretation is explicitly not universal (“4KS interpreted tags differently”), so unsupported cores could misbehave.
- Study notes: this is hardware bring-up code rather than a generic memory subsystem feature; the embedded write/read self-test for DSPRAM is notable.
