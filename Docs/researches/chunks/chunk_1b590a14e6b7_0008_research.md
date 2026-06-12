# Chunk Research: chunk_1b590a14e6b7_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 17185-19730

## Scope and Role

This chunk is a generated-style register bitfield mask header segment for AMD GC 9.0 graphics hardware. It contains only C preprocessor `#define` constants: each register field is represented by a `__SHIFT` constant and a matching `_MASK` constant. There are no functions, types, variables, includes, or executable statements in this range.

The chunk defines 2,139 macros across graphics front-end, primitive assembly, scan converter, depth/color buffer, and command processor register families. These macros are consumed by driver code that composes, extracts, or validates MMIO/packet register values, usually together with register offset headers and helper macros elsewhere in the AMDGPU driver.

## API Surface

The exported API in this chunk is the macro namespace itself. Each macro follows the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the 32-bit register value.

Major register groups visible in this chunk:

- `VGT_*` vertex grouper/tessellation/geometry/streamout controls: `VGT_GROUP_*`, `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, DMA draw setup, primitive ID controls, GS ring item sizes, tessellation distribution, shader stage enablement, LS/HS configuration, transform feedback parameters, streamout configuration, and vertex reuse/deallocation controls.
- `PA_*` primitive assembly and scan converter controls: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, centroid priorities, line control, anti-aliasing configuration, polygon offset, viewport clip/discard adjustments, MSAA sample locations and masks, shader control, binning controls, conservative rasterization control, and NGG mode control.
- `DB_*` depth buffer/stencil/result controls: `DB_HTILE_SURFACE`, stencil compare state registers, preload control, and alpha-to-mask state.
- `CB_COLOR0_*` through `CB_COLOR7_*` color buffer target state: base addresses, base extensions, view ranges, format/info fields, attribution fields, DCC controls, CMASK/FMASK/DCC bases, and clear words. The eight color target groups are structurally repeated with only the color slot number changing.
- `CP_*` command processor and `SCRATCH_*` state after the `gc_gfxudec` address block marker at line 19079: EOP addresses/data/fences, streamout/stat counter addresses, shader invocation counters, scratch registers, append/atomic/preop addresses, semaphore/wait addresses, DMA controls, coherency controls, indirect buffer offsets and bases, completion status, metadata bases, and indirect draw/dispatch addresses.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the declarative ordering of register blocks:

1. The chunk starts in the middle of `VGT_GROUP_PRIM_TYPE`, then defines VGT grouping, GS mode, PA scan converter mode, VGT DMA/draw/streamout/tessellation/shader-stage, DB, and PA rasterization state.
2. It then defines repeated `CB_COLORn_*` target state for color targets 0 through 7.
3. At line 19079, the comment `addressBlock: gc_gfxudec` marks a transition into command processor register state.
4. The remainder defines CP event, counter, scratch, append, atomic, semaphore, DMA, coherency, indirect buffer, completion, metadata, and indirect draw/dispatch address field macros.

Driver control flow using these macros is outside this chunk. Typical usage will be in register programming paths that shift values by `__SHIFT`, mask values with `_MASK`, and combine fields into packet or MMIO writes.

## State Model

This range models packed 32-bit hardware register state. Important state families include:

- VGT front-end state for primitive grouping, GS mode, on-chip GS sizing, draw payloads, primitive ID reset/enablement, streamout, tessellation distribution, shader stage enablement, and TF parameters.
- PA scan conversion state for MSAA enablement, scissor behavior, tile/binning walk controls, centroid priority ordering, line control, AA sample positions, AA masks, conservative rasterization, and NGG mode.
- DB state for HTILE layout, stencil result compare state, preload behavior, and alpha-to-mask behavior.
- CB render target state for eight color attachments, including base addresses, format/number type, compression and fast-clear metadata, DCC, CMASK, FMASK, and tiling/layout attributes.
- CP state for GPU-written counters/fences, pipe statistics, scratch registers, append/atomic data, semaphore waits/signals, CP DMA source/destination/command fields, coherency flush/invalidate controls, indirect buffer/ring buffer offsets and base addresses, completion status, metadata base addresses, and indirect draw/dispatch addresses.

Many fields encode addresses split into low and high registers. Low address fields frequently occupy the full 32-bit low word or are alignment-shifted, while high address fields are commonly 16-bit masks. Several buffer base low fields encode alignment by shifting from bit 2 or bit 5 and masking off low alignment bits.

## Dependencies and Integration Points

This header chunk depends on the surrounding generated ASIC register header set for actual register offsets and packet/register write helpers. The `_sh_mask.h` file provides only field positions and masks; code that writes hardware generally also needs the corresponding register address constants from sibling GC 9.0 register headers.

Expected consumers include AMDGPU graphics initialization, command submission, ring setup, draw/dispatch packet construction, render backend programming, shader stage setup, streamout setup, MSAA/rasterizer setup, and CP DMA/coherency paths. The macro names are hardware ABI identifiers, so their exact spelling and values are part of the internal driver contract.

The repeated `CB_COLOR0_*` through `CB_COLOR7_*` layouts imply array-style programming in consumers: code can select target-specific register offsets while using the same field layout semantics. The chunk itself does not provide such an abstraction.

## Risks and Edge Cases

- Bitfield mistakes are high impact: an incorrect mask or shift can silently program the wrong GPU field, affecting rendering correctness, synchronization, memory addresses, or cache/coherency behavior.
- Address fields are especially sensitive. Several low address registers mask alignment bits, and high address registers often expose only 16 bits. Consumers must preserve the expected alignment and split address values consistently with these masks.
- Repeated color target definitions create copy/paste risk. The `CB_COLORn_*` groups should remain structurally identical unless the hardware spec intentionally differs per target.
- Some macros expose reserved fields, for example in `VGT_GS_MODE`. Consumers should avoid using reserved bits unless required by hardware programming sequences documented elsewhere.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers treating these constants as 32-bit register masks. Type promotion or signedness assumptions in consumer code can matter if values are not cast or combined carefully.
- CP coherency, semaphore, DMA, and EOP fields are synchronization-sensitive. Misuse in consumers may cause stale memory visibility, waits that never complete, or incorrect fence/counter writes.

## Unresolved Cross-Chunk References

- The first visible lines are the tail of `VGT_GROUP_PRIM_TYPE`; its comment header and earlier fields are outside this chunk.
- The source range starts after earlier GC 9.0 mask definitions and likely relies on file-level guards, generated header metadata, and earlier register groups outside this chunk.
- Actual register offsets for these masks are not in this chunk; they must be resolved from sibling register offset headers or earlier/later parts of this generated include set.
- The chunk ends at `CP_DISPATCH_INDR_ADDR_HI__ADDR_HI_MASK`. No later context is visible here, so additional CP fields may continue in a following chunk.
