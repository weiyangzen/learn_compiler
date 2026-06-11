# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_hwseq.h

Source group: `group-001430-beb7b74d5f37`
Grouped report: `Docs/researches/groups/group-001430-beb7b74d5f37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn42/dcn42_hwseq.h`
- Purpose: declaration header for DCN4.2-specific hwseq additions.
- Important symbols/configuration: exposes init, MPCC update, CM histogram programming, RMCM/MCM LUT functions, bandwidth/PG helpers, root-clock control, DMUB lock helpers, stereo setup, and boot power-down.
- Dependencies: includes `dc.h` and `hw_sequencer_private.h`; unlike the DCN4.01 header it is narrower and focused on DCN4.2 deltas.
- Integration role: defines the entrypoints consumed by `dcn42_init.c` and separates DCN4.2-only behavior from reused DCN4.01 code.
- Risks: the header mixes high-level lifecycle functions with low-level PG primitives, so callers must understand sequencing expectations.
- Study notes: best used alongside `dcn42_init.c` to see which of these hooks are actually installed.
