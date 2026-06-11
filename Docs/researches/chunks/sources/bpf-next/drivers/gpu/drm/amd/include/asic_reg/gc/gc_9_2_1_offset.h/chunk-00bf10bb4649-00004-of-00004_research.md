## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`

This chunk is the tail of an AMD GPU register-offset header for the `gc_9_2_1` graphics core register map. It contains preprocessor constants mapping symbolic DIDT-related register names to numeric offsets, then closes the header guard with `#endif`.

Important visible symbols are `ixDIDT_TCP_*`, `ixDIDT_*_STALL_EVENT_COUNTER`, and `ixDIDT_*_EDC_THRESHOLD` macros. The offsets cover TCP throttle/control/status registers, TCP weight registers, EDC stall patterns and delays, stall event counters for SQ/DB/TD/TCP/DBR blocks, and per-block control/threshold registers.

Dependencies are purely preprocessor-level: consumers include this header and use these constants when programming or reading ASIC registers. No functions, types, or runtime logic are visible in this chunk.

Integration role: this file likely supports AMDGPU register access code by giving stable names to hardware offsets for GC 9.2.1. These constants are ABI/binary-tooling relevant in the sense that incorrect offsets would cause MMIO/register access to target the wrong hardware register.

Risks and study notes: the first visible line is only `0x006b`, so this chunk begins mid-definition and cannot be interpreted alone. The register values are dense and hardware-specific; edits should be treated as generated or specification-derived data unless the source register database is available. The closing `#endif` indicates this is the final part of the header.
