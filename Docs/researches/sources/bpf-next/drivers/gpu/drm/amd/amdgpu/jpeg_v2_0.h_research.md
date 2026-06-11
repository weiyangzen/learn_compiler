# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.h

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.h`
- Purpose: internal register-offset constants and exported helpers for JPEG v2.0 ring packet emission.
- Important symbols: many `*_INTERNAL_OFFSET` constants, `JRBC_DEC_EXTERNAL_REG_WRITE_ADDR`, ring emission helper prototypes, and `jpeg_v2_0_ip_block`.
- Integration role: later JPEG versions reuse several `jpeg_v2_0_dec_ring_*` helpers instead of reimplementing packet encoders.
- Risks/study notes: these constants define the packet-addressing ABI expected by shared ring emit code.
