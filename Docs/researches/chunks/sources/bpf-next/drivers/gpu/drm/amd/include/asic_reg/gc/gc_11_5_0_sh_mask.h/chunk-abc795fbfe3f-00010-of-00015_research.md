## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial generated-style AMD GPU register bitfield mask header for GC 11.5.0. This chunk contains only C preprocessor `#define`s for register field shifts and masks; there are no functions, types, includes, or visible include guards in this slice.

Purpose: provide canonical bit positions for programming or decoding GPU registers. The definitions follow the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Important visible groups:

- `SPI_RESOURCE_RESERVE_CU_3` through `SPI_RESOURCE_RESERVE_CU_15`: per-CU reserved resource fields for `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS`.
- `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15`: enable/type/queue masks for per-CU resource reservation.
- `gc_gfxudec` block: many command processor, DMA, scratch, fence, semaphore, indirect buffer, geometry, raster, GDS, and SPI control registers.
- `CP_DMA_*`: ME/PFP DMA source/destination/control/command fields, including VMID, TMZ, cache policy, volatile flags, and byte count.
- `CP_EOP_DONE_*`, `CP_APPEND_*`, `CP_WAIT_SEM_*`, `CP_SIG_SEM_*`: fence, event, append, and semaphore programming fields.
- `GE_*`, `VGT_*`, `PA_SC_*`: draw/geometry setup, primitive/index configuration, screen/trap state, VRS rate, and line stipple fields.
- `GDS_*`: global data share read/write, atomics, ordered append, streamout counters, and GWS resource fields.
- `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL*`, `SPI_ATTRIBUTE_RING_*`: shader processor/interpolator configuration and throttling fields.
- `gc_cprs64dec` block: RS64/MES/MEC/GFX command processor micro-engine registers, including instruction pointers, interrupt state, cache controls, doorbells, local apertures, scratch/general-purpose registers, and perf count controls.

Dependencies and integration role: this header is a low-level register-description companion, likely consumed alongside register address headers and AMDGPU helper macros that compose field values from masks/shifts. It is ABI/binary-tooling relevant because these constants encode hardware-visible bit layouts; debuggers, register dump decoders, firmware bring-up paths, and command submission code can depend on exact values.

Risks:

- The chunk starts and ends mid-file; visible context is incomplete.
- Masks are suffixed with `L`, so consumers should be careful about host `long` width/sign behavior when combining with wider values.
- Some field names preserve hardware/spec spelling, including apparent typos such as `SRC_VOLATLE`, `Z_PASS_ACITVE`, and `DISP_INDIRECT_ACTIVE`; do not “fix” names without checking generated sources and all users.
- Reserved/obsolete fields are explicitly represented, e.g. `reserved27`, `reserved31`, `OBSOLETE`, `UNUSED`; writes should preserve documented reserved-bit behavior.
- Address low fields often start at shift `0x2` or `0x3` with aligned masks, indicating required address alignment. Incorrect packing can silently target wrong memory/register locations.

Study notes: treat this file as generated register ABI data, not hand-authored logic. The useful way to read it is by register family: CP for command processor, GE/VGT/PA for draw pipeline setup, GDS for shared/global data operations, SPI/SQ for shader-side behavior, and MES/MEC/GFX_RS64 for micro-engine control.
