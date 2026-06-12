# Chunk Research: chunk_a5977ea90a26_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 19606-22329

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains preprocessor constants only: register comments introduce macro groups, and the macros define `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` values for use by register composition helpers.

The range starts inside `CB_COLOR1_INFO`, so the first visible lines are mask definitions whose matching shifts are in the previous chunk. It then completes the tail of color render target 1, defines the repeated color-buffer layout for render targets 2 through 7, enters `// addressBlock: gc_gfxudec` for command processor, graphics pipeline, trace, GDS, and SPI configuration fields, enters `// addressBlock: gc_perfddec` for hardware performance counter data registers, covers ATC L2 and MC VM L2 performance counter readback blocks, and ends in the beginning of `// addressBlock: gc_perfsdec` after the first two `CPG_PERFCOUNTER*_SELECT*` selector fields.

The chunk has 2,104 visible `#define` lines and 610 comment/register marker lines. It defines no functions, structs, enums, typedefs, or executable C statements.

## APIs And Data Defined

- Public API surface is the macro namespace consumed by AMD register helpers. `REGISTER__FIELD__SHIFT` gives the low bit of a hardware field, while `REGISTER__FIELD_MASK` gives the already-positioned 32-bit mask.
- `CB_COLOR1_*` continues from a prior chunk. This chunk completes its `INFO` masks and defines `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base registers, clear words, and DCC base extension fields.
- `CB_COLOR2_*` through `CB_COLOR7_*` define six full color render target slots. Each target has the same layout: base and base extension, `ATTRIB2`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base and extension, clear words, and DCC base and extension. Key fields cover surface dimensions, mip/slice selection, format and number type, component swap, fast clear, compression, blend controls, DCC enable, swizzle modes, sample/fragment counts, resource type, RB/pipe alignment, DCC block sizing, color transform, lossy precision, and 256-byte-aligned metadata addresses.
- `gc_gfxudec` starts with command processor writeback, streamout, and query/statistics state: EOP done address/data/fence registers, streamout address registers, primitive written/needed counters, pipeline statistics addresses, IA/VGT/PA/SC invocation counters, and streamout/pipeline statistics controls.
- The same address block includes CP scratch and append/atomic state, PFP/ME/GDS atomic preop values, append buffer addresses and fence data, ME memory read/write addresses/data, semaphore wait/signal address fields, wait timeouts, CP DMA controls and source/destination/command registers, coherency control/base/size/status fields, and PFP indirect-buffer/load controls.
- CP command buffer and queue state includes ring/IB offsets, preamble ranges, CE and PFP/ST base/buffer-size registers, EOP done event/data/context controls, completion status, predicate visibility, metadata base addresses, indirect draw/dispatch addresses, index base/type, GDS backup address, and sample status bits.
- Graphics pipeline state in `gc_gfxudec` includes `GRBM_GFX_INDEX`, VGT primitive/index/draw/tessellation registers, WD position/control/index buffer bases, `IA_MULTI_VGT_PARAM`, line stipple and screen extent/trap registers, SQ thread trace base/size/mask/token/perf/control/mode/status/userdata, SQC cache/writeback controls, texture address constants, DB occlusion/Z-pass count registers, and GDS read/write/atomic/GWS/OA resources.
- `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, and `SPI_CONFIG_CNTL_2` expose shader processor input/output and wave-launch configuration fields such as GPR write priority, exp priority, interpolation and PS scheduling controls, reuse disable, and CU load balancing.
- `gc_perfddec` defines performance counter readback registers for CPG/CPC/CPF, GRBM and per-shader-engine GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI. Most are low/high halves with `PERFCOUNTER_LO` or `PERFCOUNTER_HI` masks.
- `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` each define a 32-bit low counter and a high register that packs a 16-bit counter high half with a 16-bit compare value.
- `gc_perfsdec` begins performance counter selector programming for CPG. `CPG_PERFCOUNTER1_SELECT` packs two 10-bit event selector fields plus SPM and counter-mode fields, and `CPG_PERFCOUNTER0_SELECT1` begins with `CNTR_SEL2` and `CNTR_SEL3` shifts only before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. Its effect is indirect: C code includes this header and uses the macros in token-pasting helper APIs to encode or decode hardware register fields.

The typical consuming flow is:

1. GC 9.1 driver code includes `gc_9_1_offset.h` for register addresses and this header for field positions.
2. Code calls helper macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
3. Those helpers paste names such as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header into bit operations.
4. The resulting value is written to an MMIO register or decoded from an MMIO read.

Because this range covers render target programming, command processor state, DMA/coherency controls, pipeline counters, thread tracing, GDS operations, and performance counters, incorrect constants can change hardware behavior without any visible C control-flow change.

## State And Data Effects

- The chunk itself is compile-time data and has no direct side effects.
- Consuming code uses these constants to program GPU-visible state: render target addresses and compression metadata, CP writeback/fence/semaphore state, streamout and pipeline statistics, scratch and append state, DMA copy addresses and command flags, cache/coherency actions, command buffer pointers, draw/dispatch/index indirect addresses, geometry and tessellation setup, raster screen/trap state, SQ trace buffers, shader processor configuration, GDS atomics/resources, and performance counter readback/selection.
- The color-buffer section encodes eight-slot render target state, but this chunk only sees the tail of slot 1 and full slots 2 through 7. The repeated layout implies an invariant that all `CB_COLORn_*` field positions stay aligned across target indexes.
- Many address fields encode alignment through masked low bits: EOP done addresses start at bit 2, semaphore low addresses start at bit 3 and also pack swap bits, CE init base starts at bit 5, IB/ST base low registers start at bit 2, and 256-byte base fields expose low and extension halves separately.
- Several 64-bit quantities are split into `_LO` and `_HI` register definitions. Examples include counters, addresses, fences, streamout bases, CP DMA source/destination addresses, metadata bases, indirect draw/dispatch addresses, and GDS backup addresses.
- Performance counter registers are mostly full-width low and high halves, but there are exceptions: PA_SU high halves are masked to 16 bits, and ATC/VM L2 high registers split counter high and compare value fields.
- Some names are hardware/API spelling contracts, including apparent typos such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE_*`. Consumers may paste these exact tokens, so spelling cannot be corrected locally without breaking builds.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; it supplies `mm...` register offsets corresponding to the field macros in this file.
- Field composition depends on AMD helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, which assume the exact generated naming convention: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Runtime users are expected in the AMDGPU and KFD GC 9 paths that include GC 9.1 register headers, especially graphics setup, command processor, GDS, perf counter, and debug/trace code.
- Semantic values for fields like `FORMAT`, `NUMBER_TYPE`, `COMP_SWAP`, `COLOR_SW_MODE`, `FMASK_SW_MODE`, `RESOURCE_TYPE`, `DST_SELECT`, `SRC_SELECT`, `CACHE_POLICY`, `WBINV_TC_OP`, `INDEX_TYPE`, `PRIM_TYPE`, `COMMAND`, `SEM_SELECT`, and `CNTR_SEL*` are not defined here. They depend on external packet/register documentation, enum tables, or driver constants.
- The header is generated from an external register database. That generator/database is not visible in this chunk, so reserved gaps, obsolete-looking names, and repeated block structure must be treated as authoritative generated output rather than hand-authored design.
- Neighboring ASIC headers such as other `gc_*_sh_mask.h` files provide useful comparisons but are not interchangeable. GC 9.1 field masks must match GC 9.1 hardware even where names resemble GC 9.0, 9.2, or 10.x definitions.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. Any shift or mask typo can compile cleanly while programming the wrong bits in GPU registers.
- Shift/mask pairs must remain mathematically consistent. For contiguous fields, the mask should match the field width at the specified shift, while full-register fields use `0xFFFFFFFFL` with shift `0x0` and some high-half fields intentionally use narrower masks.
- Macro names are ABI-like source contracts for token-pasting helpers. Renaming, spelling cleanup, or changing `__SHIFT`/`_MASK` style would break consumers even if the numeric value is unchanged.
- The chunk begins mid-register. The `CB_COLOR1_INFO__FAST_CLEAR_MASK` through `CB_COLOR1_INFO__CMASK_ADDR_TYPE_MASK` definitions do not have visible matching shifts in this range, but those shifts are expected in the previous chunk.
- The chunk ends mid-register. `CPG_PERFCOUNTER0_SELECT1__CNTR_SEL2__SHIFT` and `CNTR_SEL3__SHIFT` are visible, but their masks and the rest of the selector/control registers are expected in the next chunk.
- Repeated `CB_COLORn_*` definitions are copy-pattern sensitive. A single target index mismatch or mask difference could affect only one render target slot and be hard to find through normal compilation.
- Address masks encode alignment and high-bit split assumptions. Widening or narrowing them can produce invalid CP DMA, semaphore, EOP, metadata, IB, ST, or color metadata addresses.
- Counter pairs must be read/programmed according to hardware ordering rules outside this header. The macros expose the fields but do not protect consumers from torn 64-bit counter reads or stale high/low pairs.
- Cache/coherency and DMA fields are high-risk because they can affect ordering, writeback, invalidation, and memory visibility. Numeric correctness is necessary but not sufficient; consumers also need correct sequencing around register writes and waits.

## Unresolved Cross-Chunk References

- Previous chunk context is required for the beginning of `CB_COLOR1_INFO`, including the register comment and shift definitions for the mask-only lines at 19606-19617.
- Earlier chunks are needed for full `CB_COLOR0` and the earlier `CB_COLOR1` base/view/format setup. This chunk alone cannot describe all render target slots from 0 through 7.
- Next chunk context is required for the completion of `CPG_PERFCOUNTER0_SELECT1` and the rest of the `gc_perfsdec` performance counter selector/control register definitions.
- Offset/base-address data is outside this file slice in `gc_9_1_offset.h` and generated SoC address-base headers.
- Hardware meanings for enumerated field values and valid programming sequences for CP DMA, coherency actions, semaphores, GDS atomics, SQ thread trace, and performance counters are outside this generated mask header.
