## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a register bitfield-definition header for AMD DCN 3.0.2 display blocks. It contains only preprocessor constants, pairing `__SHIFT` and `__MASK` macros for MMIO register fields so driver code can pack/unpack hardware register values without hardcoding bit positions. The visible slice spans multiple replicated hardware instances: `HUBP1/2/3`, `HUBPREQ1/2/3`, `HUBPRET1/2/3`, `CURSOR0_1/0_2`, and `DC_PERFMON7/8`.

Important symbol groups in this chunk:
- `HUBP*_DCSURF_*`: surface format/addressing/tiling/viewport/request sizing and hubp control. Key fields cover pixel format, rotation, mirroring, swizzle mode, primary/secondary viewport coordinates, chunk/meta/PTE sizing, blanking, underflow/timeout, clock gating, and VM page size.
- `HUBPREQ*_DCSURF_*`: surface pitch and address programming for primary/secondary/meta surfaces, including chroma (`*_C`) planes and split low/high address registers. `SURFACE_CONTROL` exposes TMZ and DCC-related bits; `FLIP_CONTROL*` and `SURFACE_FLIP_INTERRUPT` define page-flip behavior, locking, stereo sync, triple buffering, and interrupt status/ack.
- `HUBPREQ*_DCN_*` timing/QoS controls: TTU watermarks, prefetch, vblank/flip/nominal request timing, cursor delivery tuning, VM/TLB aperture control, and memory power controls. These fields look central to display fetch scheduling and latency hiding.
- `HUBPRET*_HUBPRET_*`: return-path / detile-buffer related controls, crossbar source selection, memory power, read-line triggers, and interrupts.
- `CURSOR0_*_*`: hardware cursor surface address, size, position, hot spot, stereo offsets, memory power, and DMDATA sideband payload/QoS/status.
- `DC_PERFMON7/8_*`: performance monitor counter selection, start/stop gating, interrupt status/ack, and 64-bit counter value access split into hi/low pieces.

Dependencies and integration role:
- This header is data-only and depends on consuming code elsewhere to combine these macros with register addresses and register-write helpers.
- The repeated `addressBlock:` comments indicate mapping to distinct hardware IP blocks/pipe instances; the same logical register layout is replicated per display pipe with instance-specific prefixes.
- The `*_HIGH` address registers show the driver must assemble wider GPU addresses from low/high halves; VMID, TMZ, TLB, and system aperture fields tie these registers into GPU VM and protected-memory flows.
- `*_C` suffixed fields indicate explicit luma/chroma split handling for planar formats.

Risks and maintenance concerns visible from the chunk:
- Extremely repetitive macro sets across instances create high copy/paste risk; a wrong prefix or mask would silently target the wrong pipe.
- Symbol spelling is part of the interface here; suspicious names like `SURFACE_INUSE_RAED_NO_LATCH` look typo-like but may be deliberate mirrorings of hardware docs, so “fixing” them would risk breaking consumers.
- Because the chunk is partial, it starts mid-definition set and ends mid-`HUBPRET3_HUBPRET_MEM_PW...`; any analysis of completeness or consistency across the full file would be unsafe.
- No type safety exists at this layer; callers must pair the correct `__SHIFT` with the matching `__MASK` and instance prefix.

Study notes:
- Read these macros by subsystem, not linearly: `HUBP` for surface/pipe state, `HUBPREQ` for fetch scheduling and flips, `HUBPRET` for detile/read-line behavior, `CURSOR` for overlay cursor path, `DC_PERFMON` for observability.
- The naming convention is regular: `BLOCK_INSTANCE_REGISTER__FIELD__SHIFT/MASK`, which makes it straightforward to grep for a register or field family.
- For understanding runtime behavior, the most informative fields in this chunk are the flip controls, TTU/QoS/vblank timing registers, VM aperture/TLB controls, and underflow/timeout status bits.
