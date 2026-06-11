# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.h`
- Purpose: declares the DCN2.01 hwseq overrides implemented in `dcn201_hwseq.c`.
- Important symbols: exported hooks include `dcn201_init_hw`, `dcn201_update_plane_addr`, `dcn201_plane_atomic_disconnect`, `dcn201_update_mpcc`, cursor/DMData helpers, `dcn201_unblank_stream`, `dcn201_pipe_control_lock`, and `dcn201_init_blank`.
- Dependencies/integration: includes `hw_sequencer_private.h` to match function signatures used in hwseq vtables.
- Risks/study notes: header exposes only the override surface; the file list itself indicates DCN2.01 reuses most other behavior from older generations.
