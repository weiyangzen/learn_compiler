# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_sdma_pkt_open.h

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_sdma_pkt_open.h`
- Purpose: hardware packet definition header for Iceland SDMA; it encodes command opcodes/sub-opcodes and per-packet bitfield packing macros.
- Important symbols/config: top-level `SDMA_OP_*` and `SDMA_SUBOP_*`; then packet families such as `SDMA_PKT_COPY_*`, `WRITE_*`, `INDIRECT`, `SEMAPHORE`, `FENCE`, `POLL_REGMEM`, `TIMESTAMP_*`, `TRAP`, `NOP`. Each field has `_mask`, `_shift`, and pack macro `FOO(x)`.
- Dependencies/integration: consumed by SDMA command emitters elsewhere in amdgpu; this header is effectively part of the driver-to-firmware/hardware ABI because it describes exact dword layout seen by the engine.
- Risks/study notes: entirely macro-based and untyped, so width/shift mistakes silently generate bad packets; many fields are repeated across packet variants, so compare families by dword numbering and address fields when tracing a command stream.
