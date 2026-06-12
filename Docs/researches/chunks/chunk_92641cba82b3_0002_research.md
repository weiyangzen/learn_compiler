# Chunk Research: chunk_92641cba82b3_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 2474-4921

## Scope

This chunk is a middle slice of the generated AMD GC 9.4.2 register-offset header. It contains only C preprocessor constants: `reg<REGISTER>` offset macros and paired `reg<REGISTER>_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The line range starts inside the previous `gc_gfxdec0` address block, whose block marker and base address appear before this chunk. The visible start continues the color-buffer target register sequence for `CB_COLOR0` through `CB_COLOR7`. After that, the chunk contains complete visible address-block sections for `gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, `gc_padec`, `gc_perfddec`, `gc_perfsdec`, `gc_pwrdec`, and `gc_rbdec`, then begins `gc_rlcpdec` and stops at `regRLC_SERDES_NONCU_MASTER_BUSY_1_BASE_IDX`.

## APIs And Data Defined

- The exported API surface is macro data for AMDGPU register-address construction. Each offset macro has a matching `*_BASE_IDX` macro in this chunk.
- The chunk contains 2,412 `#define` directives: 1,206 register offset macros and 1,206 base-index macros.
- `reg<REGISTER>` macros define generated register offsets such as `regCB_COLOR0_VIEW 0x031b`, `regCP_EOP_DONE_ADDR_LO 0x2000`, `regGRBM_CNTL 0x0000`, `regCGTS_SM_CTRL_REG 0x5000`, and `regRLC_CNTL 0x4c00`.
- `reg<REGISTER>_BASE_IDX` macros select the generated GC base segment used by SOC15 address helpers. In this chunk 1,022 base-index definitions use `1` and 184 use `0`.
- Numeric offsets are not globally unique in the chunk. There are visible aliases where different symbolic register names share one offset, especially in `gc_hypdec` CP/RLC hypervisor-visible aliases and generated CP microcode address/data views.

Major visible register families include:

- `CB_COLOR*` render-target color buffer registers: base/base-ext, `ATTRIB2`, view, info, attrib, DCC control/base/base-ext, CMASK/FMASK base and extension registers, and clear words for color targets 0-7. The first target starts mid-block at `regCB_COLOR0_VIEW`, so earlier `CB_COLOR0_BASE`, `CB_COLOR0_BASE_EXT`, and `CB_COLOR0_ATTRIB2` are outside this chunk.
- `gc_gfxudec` user/decode block registers: CP end-of-pipe done/fence addresses, stream-out addresses, primitive written/needed counters, scratch registers, VGT stream-out controls, VGT DMA/index/state registers, shader SPI debug/trap and thread-trace controls, SQ shader/TBA/TMA and performance controls, DB/CB/PA/SX/TCP/TCC/TCA/TA/TD/GDS/RLC/RMI performance counter data, and SPI configuration/wave-limit controls.
- `gc_grbmdec`: GRBM control/status, power, soft reset, clock enable, read/write error, interrupt/trap, chip revision, GFX control, UTCL2 invalidation range, chicken bits, fence ranges, scratch registers 0-7, and async VF violation data.
- `gc_hypdec`: hypervisor and virtualized CP/RLC accessors, including CP PFP/ME/MEC microcode address/data aliases, RLC GPU IOV doorbell, scheduler and config registers, hypervisor semaphore registers, and SDMA status/busy status registers for instances 0-7.
- `gc_padec`: PA/VGT geometry, binning, primitive assembly, stream-out, and scan-converter controls, including VGT debug/perf/count/config registers, PA SC/CL/SU controls, binner counters, screen/scissor/window/guardband-style setup, and tile steering controls.
- `gc_perfddec`: performance counter data registers. It exposes low/high counter data for CPG/CPC/CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI, plus CP latency statistics data.
- `gc_perfsdec`: performance counter selector/control registers matching many of the `gc_perfddec` data blocks. It includes select registers for CPG/CPC/CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI plus block-level counter control registers.
- `gc_pwrdec`: clock-gating, power, compute-unit, shader/TCP/cache clock, and GRBM CGTT controls. The largest repeated pattern here is `CGTS_CU0` through `CGTS_CU15` control registers for SP, LDS/SQ, TA/SQC, SP1, and TCPI controls, followed by many `CGTT_*_CLK_CTRL` and `CGTT_*_SCLK_CTRL` registers.
- `gc_rbdec`: DB/RB/GB/CB backend registers, including DB debug/render/cache/HTILE/stencil/DFSM controls, occlusion counters, CC/RB redundancy/backend disable controls, GB address/backend/GPU/tile/macro-tile mode registers, CB hardware/memory arbiter/DCC config registers, and user-facing RB redundancy/backend disable registers.
- `gc_rlcpdec` start: RLC control/status/safe-mode, RLCV command, reference clock timestamp, GPM timer interrupt/control/status, load-balancer counter max, and initial SERDES non-CU master mask/busy registers.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow indirectly when AMDGPU code compiles register tables or constructs MMIO addresses.

The typical consuming flow is:

1. A GC 9.4.2 implementation file includes this header and `gc_9_4_2_sh_mask.h`.
2. SOC15 helper macros receive a symbolic register name, paste it to `reg<name>` and `reg<name>_BASE_IDX`, and combine the selected base segment with the offset.
3. Driver code uses the computed address in MMIO reads, writes, register golden-setting tables, debug/trap setup, RLC access, performance counter setup, KFD debug support, or graphics initialization.

Visible consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`, both of which include this offset header together with the matching mask/shift header.

## State And Data Effects

- This header slice has no mutable C state and performs no reads or writes itself.
- Its constants are compile-time inputs to hardware MMIO address generation.
- Hardware state reached through consumers includes color buffer render target setup, DCC/CMASK/FMASK state, CP end-of-pipe/fence/stream-out state, shader debug and trap state, SQ/SPI thread trace and performance state, GRBM control/status/reset/error state, hypervisor/virtualization access state, PA/VGT geometry and rasterization state, performance monitor selection/data state, clock/power-gating controls, RB/DB/GB backend/tile state, and the start of RLC control/timer state.
- The `*_BASE_IDX` value is as important as the offset. The same numeric offset can resolve to a different absolute address if paired with the wrong base segment.
- Repeated instance patterns encode hardware topology: color targets 0-7, CU controls 0-15, GB tile modes 0-31, GB macro-tile modes 0-15, SQ perf counters 0-15, PA_SC perf counters 0-7, SPI perf counters 0-5, and many 0-3 or 0-7 counter/register groups.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` includes this header for GC 9.4.2/Aldebaran register programming. The visible usage includes golden settings such as `regGB_ADDR_CONFIG`, register tables, and many `SOC15_REG_ENTRY`/`SOC15_REG_GOLDEN_VALUE` references.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` includes this header for KFD/debug support. Visible usage includes TCP watch register stride and `SOC15_REG_OFFSET(GC, 0, regTCP_WATCH*)` address construction.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h` supplies the matching field masks and shifts. This chunk defines offsets only; field semantics require the mask header.
- SOC15 register helper macros and base-address data, including `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY`, `SOC15_REG_GOLDEN_VALUE`, and related GC base-segment tables, are external dependencies. This chunk only supplies the register offset and base-index tokens they consume.
- Neighbor chunks of the same file supply the include guard, earlier address blocks, earlier parts of `gc_gfxdec0`, the rest of `gc_rlcpdec`, later GC address blocks, and the closing `#endif`.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single changed offset or base index can silently redirect MMIO to a wrong graphics register while still compiling.
- Macro names are part of the API. Token-pasting users depend on exact `reg` prefixes, instance numbers, and `_BASE_IDX` suffixes.
- Offset/base-index pairs must stay aligned. This chunk is locally balanced, but it starts and ends inside larger address-block context, so block-level validation must include adjacent chunks.
- Duplicate offsets must be reviewed as possible generated aliases, not automatically treated as errors. Visible examples include hypervisor and non-hypervisor CP microcode register names sharing offsets.
- Repeated performance-counter and instance blocks are easy to corrupt through copy/paste. A wrong instance number in a macro name can compile while selecting another color target, CU, tile mode, shader engine, counter, or backend register.
- Base-index transitions are meaningful: many `gc_gfxudec`, `gc_hypdec`, `gc_perfddec`, `gc_perfsdec`, `gc_pwrdec`, and `gc_rlcpdec` registers use base index `1`, while GRBM/PA/RB-style blocks in this slice use base index `0`.
- This is generated hardware contract data. Manual edits should be treated as high risk unless backed by an authoritative register-map change.

## Unresolved Cross-Chunk References

- Lines before 2474 contain the header guard, license, earlier address blocks, the `gc_gfxdec0` block marker and base address, and the missing beginning of the `CB_COLOR0` register group.
- Lines after 4921 contain the rest of `gc_rlcpdec`, additional GC register blocks, and the closing include guard. RLC behavior cannot be summarized from this chunk alone.
- Field-level behavior for every visible register depends on `gc_9_4_2_sh_mask.h`, which is outside this requested chunk.
- Absolute MMIO addresses cannot be derived from this chunk alone because the SOC15 base segment table and helper macro definitions are external.
- The generator or hardware register database that explains address gaps, aliases, and block ordering is not present in the chunk.
