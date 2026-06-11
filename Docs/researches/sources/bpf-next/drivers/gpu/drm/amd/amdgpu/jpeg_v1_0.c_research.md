# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.c`
- Purpose: first-generation JPEG decode ring driver for amdgpu, handling ring programming, IB submission, fence/trap emission, interrupt processing, and a narrow command parser.
- Important symbols: `jpeg_v1_0_decode_ring_*` helpers, `jpeg_v1_0_start`, `jpeg_v1_0_sw_init`, `jpeg_v1_dec_ring_parse_cs`, `jpeg_v1_0_decode_ring_vm_funcs`, and `jpeg_v1_0_irq_funcs`.
- Configuration/protocol: hand-assembles `PACKETJ` command streams, including special register-window handling for certain external register ranges; `emit_frame_size`/`emit_ib_size` encode ABI expectations for scheduler sizing; fence logic writes GPCOM registers plus a trap packet.
- Dependencies/integration: relies on SOC15 register macros, `amdgpu_ring`, `amdgpu_irq_add_id`, fence processing, VM flush helpers, and VCN power-management helpers (`vcn_v1_0_set_pg_for_begin_use`, `vcn_v1_0_ring_end_use`). It plugs into `adev->jpeg.inst->ring_dec`.
- Risks: parser is very restrictive and rejects anything outside a small allowlist; `begin_use` waits on VCN decode/encode rings and shares a workaround mutex, so JPEG scheduling is coupled to VCN state; patch-ring setup writes far ahead in the ring buffer and depends on scheduler submission sizing.
- Study notes: this version is the most self-contained view of the JPEG packet protocol. Later generations reuse the same conceptual ring contract but move toward shared helpers and newer register layouts.
