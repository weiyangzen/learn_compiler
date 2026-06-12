# Chunk Research: chunk_4427237c9a3f_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 24814-27466

## Scope

This chunk is a generated AMD GPU GC 10.3 register field header fragment. It contains C preprocessor `#define` constants for register bit shifts and masks; it does not define functions, structs, runtime control flow, or storage. The macros are consumed by driver code together with the matching offset/default headers to compose, decode, and validate MMIO register values for this ASIC generation.

The range starts in the middle of the `CB_COLOR7_PITCH` register group, then finishes color-buffer target 7 metadata and auxiliary base-extension macros. It then enters the `gc_gfxudec` address block with command processor, scratch, DMA, coherency, geometry, rasterization, shader cache, depth-buffer, GDS, and SPI remap fields. The chunk next enters `gc_cprs64dec` for MES control/status fields, and ends inside `gc_gusdec` GUS/SDP arbitration and credit-reservation fields.

## APIs and Macro Interfaces

The public interface is a set of naming-convention macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for the field within a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: field mask already shifted into register position.

Visible macro families include:

- `CB_COLOR7_*`: color target 7 slice/view/info/attribute/DCC/CMASK/FMASK/clear-word/DCC-base fields. `CB_COLOR7_INFO` exposes format, number type, component swap, fast clear, compression, blend, FMASK, DCC, CMASK address type, and tiling flags. `CB_COLOR7_DCC_CONTROL` exposes DCC compression policy and lossy precision controls.
- `CB_COLOR[0-7]_{BASE,CMASK_BASE,FMASK_BASE,DCC_BASE}_EXT`: 8-bit high address-extension fields for color, CMASK, FMASK, and DCC base registers.
- `CB_COLOR[0-7]_ATTRIB2` and `CB_COLOR[0-7]_ATTRIB3`: repeated per-render-target metadata for mip dimensions, max mip, width/height, depth, metadata linearity, color/FMASK swizzle modes, resource type/level, pipe alignment, and VRS rate hint enable.
- `CP_*` and `SCRATCH_*` in `gc_gfxudec`: EOP fence/writeback addresses and data, stream-out and primitive counters, pipe stats, scratch registers and atomics, append/fence registers, DMA control and address registers, coherency registers, indirect-buffer offsets and bases, metadata bases, draw/dispatch/index addresses, and command buffer sizing.
- `RLC_GPM_PERF_COUNT_*`, `GRBM_GFX_INDEX`, `VGT_*`, `GE_*`, `WD_*`, `IA_MULTI_VGT_PARAM_PIPED`, and `PA_SC_*`: graphics indexing, primitive/topology, streamout, geometry, work distributor, pipeline trap/screen extent, and line stipple fields.
- `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `TA_CS_BC_BASE_ADDR*`, and `DB_*`: shader trace userdata, shader cache control/status, texture address base, depth occlusion, and z-pass counter fields.
- `GDS_*`: GDS read/write/burst, atomic, GWS resource, ordered-append, and ring-size fields.
- `SPI_*_REMAP`: reserved full-register masks for SPI remap registers.
- `CP_MES_*` in `gc_cprs64dec`: MES program counter/vector, pipe resets/active bits, priorities, interrupt state, scratch/data registers, RISC-style status/cause/cycle/time/instruction/vendor/mhart registers, I-cache/D-cache operations, doorbell controls, general-purpose registers, DM index/data, and perf/interrupt status fields.
- `GUS_*` in `gc_gusdec`: IO/DRAM combine flush controls, age-rate/age-coefficient/queuing/fixed/urgency/quantum priorities, group burst limits, SDP arbitration final controls, VC priority, credits, tag reserves, and the start of VCC reserve credits.

These definitions are intended for compile-time use in expressions such as `(value << FIELD__SHIFT) & FIELD_MASK`, `reg & FIELD_MASK`, or driver helper macros that set/clear fields.

## Control Flow

There is no executable control flow in this chunk. The ordering is generated data flow:

1. Complete the color-buffer target 7 mask sequence started in the previous chunk.
2. Emit repeated color-buffer extension and attribute groups for render targets 0 through 7.
3. Open `// addressBlock: gc_gfxudec` and list command-processor, graphics, cache, DB, GDS, and SPI-remap register fields.
4. Open `// addressBlock: gc_cprs64dec` and list MES control/status/register fields.
5. Open `// addressBlock: gc_gusdec` and list GUS arbitration, priority, burst, SDP QoS, credit, and reserve fields.

The comments are the only local structure. They group macros by register and address block, and downstream readers should treat them as register-map metadata rather than behavior.

## State and Data

This chunk introduces only preprocessor symbols. It does not allocate data, mutate state, perform MMIO, or define initialization order. The state represented by the macros is external hardware state in GC 10.3 registers.

Notable field-state categories visible here:

- Render-target state: color buffer format, layout, compression, DCC behavior, auxiliary surface base extensions, mip geometry, swizzle modes, and resource-level metadata.
- Command processor state: EOP completion writes, fences, streamout/stat counters, scratch registers, DMA commands, indirect-buffer bases/sizes, coherency windows, index/dispatch/draw addresses, and completion bits.
- Graphics pipeline state: primitive/index controls, geometry and work-distributor bounds, streamout buffer fill sizes, user VGPR enables, stereo/trap/screen extent registers, and cache-control bits.
- GDS/GWS/OA state: direct read/write registers, atomic operand/result registers, global wave sync resource counters, ordered append address/control, and ring sizing.
- MES state: program/vector pointers, pipe reset/active/priority controls, interrupt and scratch registers, machine status/cause/time/cycle counters, cache operations, doorbells, general-purpose registers, and performance/interrupt status.
- GUS/SDP state: IO and DRAM arbitration weights, aging, queuing, urgency modes, quantum thresholds, burst limits, virtual-channel priorities, tags, credits, and reserve pools.

Several fields expose reserved/unused bits as masks, including `SCRATCH_REG_ATOMIC__reserved*`, `UCONFIG_RESERVED_REG*`, `GDS_*__UNUSED*`, and full-width `SPI_*_REMAP__RESERVED_MASK`. Those symbols make reserved-bit handling explicit but do not define safe values by themselves.

## Dependencies

This header fragment depends on the surrounding generated header contract:

- The include guard, copyright, and generation context are outside this chunk near the top of `gc_10_3_0_sh_mask.h`.
- Register address offsets are not defined here; consumers must include the matching `gc_10_3_0_offset.h` symbols when performing MMIO.
- Reset/default values are not defined here; consumers must use the matching `gc_10_3_0_default.h` where defaults matter.
- Field names and widths are tied to AMD GC 10.3 hardware documentation or generator input. Similar names in other ASIC-generation headers are not guaranteed to have identical bit layouts.
- Driver code must supply the read/write helpers and any field-preparation helpers; this chunk only provides constants.

## Risks and Edge Cases

- The chunk boundaries split register groups. Line 24814 is only `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`; the corresponding register comment and shift fields are in the previous chunk. Line 27466 ends before `GUS_SDP_VCC_RESERVE0__VC4_CREDITS_MASK`, which appears in the next chunk.
- Masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. On uncommon C ABIs where `long` width differs from expectations, expression signedness and promotion may matter; Linux driver code normally relies on fixed-width register helper patterns to avoid this becoming observable.
- Many address fields are split into low/high registers and some low fields begin at bit 2 or bit 5, reflecting alignment requirements. Consumers must not treat the masks as full unaligned byte addresses.
- `*_HI` address masks are often only `0x0000FFFFL` or `0x000000FFL`; using them with wider physical addresses requires the matching high-address convention from the hardware programming sequence.
- Reserved and obsolete fields are exposed. Writing reserved masks directly can be unsafe unless the relevant programming guide or existing driver sequence says the bits are writable.
- Repeated per-target/per-pipe macro names are easy to mix up by index, especially `CB_COLOR[0-7]_*`, primitive counter slots 0-3, streamout buffers 0-3, and MES/GUS pipe/group indices.
- Typos inherited from the generated register database, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE`, are part of the API. Correcting spelling locally would break consumers that use the generated symbol.
- The GUS priority and quantum fields encode many small adjacent fields. Incorrect shifts or masks would change arbitration behavior, so cross-version copy/paste must be avoided.

## Unresolved Cross-Chunk References

- The `CB_COLOR7_PITCH` register group begins in chunk 0010; this chunk only contains its final `FMASK_TILE_MAX_MASK` line.
- The `GUS_SDP_VCC_RESERVE0` group continues in chunk 0012 with `VC4_CREDITS_MASK` before moving to `GUS_SDP_VCC_RESERVE1` and later GUS registers.
- Earlier chunks define the start of the color-buffer address block and the complete `CB_COLOR0` through `CB_COLOR6` base/info/control groups that this chunk mirrors for target 7 and extends through ATTRIB2/ATTRIB3.
- Later chunks are needed to complete the GUS/SDP request-control, miscellaneous, latency, error, and any following GC register blocks.
- Actual consumers of these macros are outside this header; this chunk does not show which AMDGPU modules include the GC 10.3 register masks or which registers are programmed during device bring-up, command submission, cache management, or MES operation.
