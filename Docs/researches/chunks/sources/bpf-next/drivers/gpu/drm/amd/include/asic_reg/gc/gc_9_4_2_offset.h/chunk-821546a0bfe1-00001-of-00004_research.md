## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 9.4.2 graphics IP block. It contains preprocessor constants mapping symbolic register names to numeric offsets, grouped by hardware `addressBlock` comments and documented base addresses. The file is protected by `_gc_9_4_2_OFFSET_HEADER`.

Important symbols are almost entirely `#define`s. Two naming families appear:

- `ix...` indirect-register offsets, especially DIDT throttling/EDC controls such as `ixDIDT_SQ_CTRL0`, `ixDIDT_DB_EDC_STATUS`, `ixDIDT_TCP_EDC_THRESHOLD`.
- `reg...` MMIO/register offsets, usually paired with `reg..._BASE_IDX`.

Visible address blocks include `didtind`, `gc_cpdec`, `gc_cppdec`, `gc_cppdec2`, `gc_cpphqddec`, `gc_didtdec`, `gc_ea_gceadec`, `gc_ea_gceadec2`, `gc_ea_pwrdec`, `gc_gccacdec`, `gc_gdsdec`, `gc_gdspdec`, and the start of `gc_gfxdec0`.

The `BASE_IDX` constants are important configuration metadata. Most command processor, GCEA, DIDT, CAC, and GDS blocks use base index `0`; the power register `regGCEA_CGTT_CLK_CTRL_BASE_IDX` and graphics context registers in `gc_gfxdec0` use base index `1`. Driver code using these macros likely combines offset plus base-index selection through AMDGPU register access helpers.

The chunk defines major GPU subsystems:

- Command processor status, queue, ring buffer, interrupt, VMID, doorbell, preemption, and ECC registers: `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`.
- HQD/MQD queue state for compute/graphics scheduling: `regCP_HQD_*`, `regCP_MQD_*`.
- DIDT/CAC/EDC power and throttling controls: `ixDIDT_*`, `regGC_DIDT_*`, `regGC_EDC_*`, `regGC_THROTTLE_*`.
- GCEA memory/address normalization, arbitration, priority, EDC, DSM, and performance-counter registers: `regGCEA_*`.
- GDS VMID partitioning, GWS/OA resources, resets, context-switch counters, and EDC counters: `regGDS_*`.
- Graphics pipeline state offsets in `gc_gfxdec0`: depth buffer, color buffer, scissor/viewport, shader interpolation, primitive assembly, tessellation, streamout, antialiasing, and rasterization registers.

Dependencies are minimal at the source level: this header has no includes and exports only macros. Its consumers depend on exact macro names and numeric values. It likely pairs with other generated headers for masks/shifts and register access helpers, but those files are not visible in this chunk.

Integration role: this is low-level ABI/hardware interface material. These constants let C driver code refer to hardware registers symbolically while emitting exact offsets expected by GC 9.4.2 silicon. Because the values encode a hardware contract, correctness matters more than local readability.

Risks and cautions:

- Several aliases intentionally share the same offset, such as `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_ECC_DMA_FIRST_OCCURRENCE`/`regCP_ECC_FIRSTOCCURRENCE`, and `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`. Consumers must preserve aliases if different code paths use different naming conventions.
- Offsets are grouped under comments with base addresses, but the macro values are not full physical addresses. Using them without the correct base/index helper would target the wrong register space.
- `BASE_IDX` changes from `0` to `1` across blocks; assuming one global base index would be unsafe.
- The chunk ends mid-definition at `regCB_COLOR0_ATTRIB2_BASE_IDX`, so this is a partial view and the complete header likely continues with more `gc_gfxdec0` graphics registers.
- Manual edits would be high risk because the file appears table/generated and contains many dense numeric constants.

Study notes: read this file as a register map, not as executable logic. The most useful way to navigate it is by subsystem prefix: `CP` for command processor/rings/queues, `GCEA` for memory fabric/address decode, `GDS` for global data share resources, `DB/CB/PA/VGT/SPI/SX` for graphics pipeline state, and `DIDT/EDC/CAC` for power/error/throttling controls.
