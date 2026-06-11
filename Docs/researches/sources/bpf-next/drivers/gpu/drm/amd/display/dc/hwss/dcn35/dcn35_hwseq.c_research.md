# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_hwseq.c`
- Purpose: DCN3.5 sequencer implementation focused on newer power-gating/root-clock control, updated HW init, cursor offload, DRR/static-screen control, and revised ODM/DSC/link handling.
- Important symbols/configuration: `dcn35_init_hw()` adds `pg_cntl`/root-clock concerns; `dcn35_calc_blocks_to_gate/ungate()` compute per-block PG state; `dcn35_hw_block_power_up/down()` and `dcn35_root_clock_control()` implement ONO sequencing; cursor offload uses shared DMUB memory via `dcn35_begin/commit/update_cursor_offload_*`; idle optimizations are restricted to active embedded-panel PSR/replay cases.
- Dependencies/integration: builds on `pg_cntl`, `dccg`, `dmub_srv`, `timing_generator`, `hpo_dp_stream_enc`, `link_srv`, and many inherited helpers from `dcn20`, `dcn31`, and `dcn32`; visible separation exists between front-end PG, root clocks, and DMUB-assisted idle optimization.
- Risks/study notes: `hpo_frl_stream_enc_acquired` is declared but never set in both gate/ungate calculations, suggesting incomplete or vestigial FRL accounting; cursor-offload code is ABI-like shared-memory programming and is highly sensitive to write-index ordering and pipe ownership.
