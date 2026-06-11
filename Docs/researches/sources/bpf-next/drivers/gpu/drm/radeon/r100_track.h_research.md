# Research: sources/bpf-next/drivers/gpu/drm/radeon/r100_track.h

Source group: `group-001781-c36c86c4f679`
Grouped report: `Docs/researches/groups/group-001781-c36c86c4f679_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r100_track.h`
- Purpose: shared state-tracking definitions for validating `r100`-family command submissions.
- Important symbols/configuration: resource limits `R100_TRACK_MAX_TEXTURE`, `R200_TRACK_MAX_TEXTURE`, `R300_TRACK_MAX_TEXTURE`, `R100_MAX_CB`, `R300_MAX_CB`; tracked resource records `r100_cs_track_cb`, `r100_cs_track_array`, `r100_cs_cube_info`, `r100_cs_track_texture`; compression tags `R100_TRACK_COMP_*`; aggregate validator state `struct r100_cs_track`.
- Dependencies: includes `radeon.h` for `struct radeon_device`, `struct radeon_bo`, and parser-related declarations. Function prototypes are implemented in `r100.c`, with `r200_packet0_check` declared for cross-generation reuse.
- Integration role: `r100.c` fills this state while parsing packets, then checks whether color/depth buffers, textures, arrays, and immediate draws fit inside referenced BOs before letting the IB execute.
- Risks: the struct mixes many “current inferred state” fields and dirty bits, so parser omissions can invalidate later checks. Arrays are fixed-size and generation-dependent; callers must keep `num_texture`, `num_cb`, and `num_arrays` coherent.
- Study notes: `cube_info[5]` stores only the non-primary cube faces because the primary face uses the main texture fields. The dirty flags explain why parsing is incremental: state is accumulated, then validated when a draw packet appears.
