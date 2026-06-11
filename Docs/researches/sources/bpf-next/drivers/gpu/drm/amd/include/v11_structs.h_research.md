# Research: sources/bpf-next/drivers/gpu/drm/amd/include/v11_structs.h

Source group: `group-001577-457f86c7b7a1`
Grouped report: `Docs/researches/groups/group-001577-457f86c7b7a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/v11_structs.h`
- Purpose: GFX11-era successor to the v10 layout header, again defining exact MQD/register-image structs for graphics, SDMA, and compute queues.
- Important symbols/configuration:
  - `struct v11_gfx_mqd`: still 512 dwords, but adds/changes fields such as `shadow_base_*`, `gds_bkup_base_*`, `fw_work_area_base_*`, checksums, control buffer address, and final `fence_address_*`.
  - `struct v11_sdma_mqd`: richer than v10, adding scheduler/preempt/debug-related fields (`sched_cntl`, `rb_preempt`, extra midcmd data, debug regs) while keeping trailing engine/queue IDs.
  - `struct v11_compute_mqd`: substantially evolved compute descriptor with dispatch packet/scratch pointers, `compute_req_ctrl`, `compute_pgm_rsrc3`, more SE thread-management registers, control-buffer/draw-ring fields, fence address, and a large `gws_*` register block at the end.
- Dependencies:
  - Same low-level dependency profile as v10: fixed-width 32-bit fields and exact declaration order.
  - Comments provide authoritative offsets; consumers likely trust those offsets more than C reflection.
- Integration role:
  - Encodes the newer generation’s queue/context-save ABI for driver-firmware-hardware interaction.
  - New control-buffer and GWS fields suggest tighter integration with firmware-managed queue control and synchronization on this generation.
- Risks:
  - Same ABI brittleness as v10, with even more opportunity for silent breakage due to the larger number of live fields.
  - Some offset comments in `v11_sdma_mqd` are visibly inconsistent around `reserved_71` onward, which is a documentation risk if humans rely on comments over declaration order.
  - No explicit static assertions on total struct size or key offsets.
- Study notes:
  - Best read comparatively against v10: same broad MQD concept, but v11 exposes more firmware-managed state and synchronization resources.
  - The end-of-struct `gws_0_val`..`gws_63_val` block is a notable generational addition and likely relevant to wave/global synchronization state.
  - The combination of named live fields plus long reserved spans strongly suggests these headers are ABI maps first and maintainable C models second.
