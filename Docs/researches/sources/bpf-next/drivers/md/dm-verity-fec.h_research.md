# Research: sources/bpf-next/drivers/md/dm-verity-fec.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-fec.h`
- Purpose: FEC configuration/header for dm-verity, including compile-time constants, per-target state, per-bio decode state, and feature-gated APIs.
- Important symbols/configuration: RS parameters `DM_VERITY_FEC_RS_N`, `DM_VERITY_FEC_MIN_ROOTS`, `DM_VERITY_FEC_MAX_ROOTS`; option names `use_fec_from_device`, `fec_blocks`, `fec_start`, `fec_roots`; `struct dm_verity_fec`; `struct dm_verity_fec_io`.
- Build gating: under `CONFIG_DM_VERITY_FEC` the full API is exposed; otherwise helpers become stubs and `DM_VERITY_OPTS_FEC` is `0`.
- Dependencies: `dm-verity.h` and `linux/rslib.h`.
- Integration role: this header is the feature boundary between generic dm-verity logic and optional FEC implementation, especially in target argument parsing and per-io lifecycle.
- Risks: flexible-array `bufs[]` sizing depends on `fec_max_nbufs(v)` and constructor-side mempool sizing staying consistent.
- Study notes: use this header to decode the target option surface and memory layout before diving into `dm-verity-fec.c`.
