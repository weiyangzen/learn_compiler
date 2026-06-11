# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.h`
- Purpose: internal sequencing header for DCN4.01 clock updates.
- Important symbols/configuration:
  - `DCN401_CLK_MGR_MAX_SEQUENCE_SIZE 30`.
  - `union dcn401_clk_mgr_block_sequence_params` packs all per-step payload variants.
  - `enum dcn401_clk_mgr_block_sequence_func` names every executable step, from SMU hardmins to DTO updates and PSR wait-loop programming.
  - `struct dcn401_clk_mgr` extends `clk_mgr_internal` with a preallocated `block_sequence[]`.
- Dependencies: `clk_mgr_internal` plus forward use of `dc_state` and `dmcu`.
- Integration role: defines the mini “instruction set” consumed by `dcn401_execute_block_sequence()`.
- Risks: correctness depends on matching the enum tag with the corresponding union member; there is no type-safe enforcement.
- Study notes: the design decouples policy derivation from side effects, which is why the `.c` file can build one sequence, execute it, then build a second.
