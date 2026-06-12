# Chunk Research: chunk_45aea4e4eaea_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 25212-27690

## Scope

This chunk is a generated AMD GC 12.0.0 register bitfield header segment. It exports C preprocessor constants only: every register field is represented by a `REGISTER__FIELD__SHIFT` value and a matching `REGISTER__FIELD_MASK` value. There are no functions, types, variables, inline helpers, or runtime branches in this range.

The range starts inside the `TA_CNTL_AUX` field list and ends inside `DB_SHADER_CONTROL`, immediately before the next `DB_DEPTH_CONTROL` register definition. It crosses several address-block comments:

- `gc_gfx_se_gfx_se_rbdec`: DB/RB backend, color buffer, global backend addressing, and cache/debug controls.
- `gc_gfx_se_gfx_se_spipdec2`: SPI queue/event and export throttling controls.
- `gc_gfx_se_rmi_gfx_se_rmidec`: RMI, UTCL1-facing RMI, scoreboard, xbar, XNACK, and spare controls.
- `gc_gfx_se_gfx_se_utcl1dec`: UTCL1 cache/hash/status controls.
- `gc_gfx_se_gfx_se_shdec`: SPI shader program resource, user data, meshlet, and request controls for PS, GS/ES, and HS/LS paths.
- `gc_gfx_se_gfx_se_spipdec`: SPI arbitration, workload pipe percentages, VMID/user accumulator, debug, compute queue reset, context-save status.
- `gc_gfx_se_gfx_se_tcpdec`: TCP watchpoint address/control fields.
- `gc_gfx_se_gfx_se_rasdec`: RAS signature capture/mask registers.
- `gc_gfx_se_gfx_se_gfxdec0`: context DB render/depth/stencil/shader control fields.

## API Surface

The public API is the macro namespace. Downstream kernel code includes this header to compose, update, or decode 32-bit GC register values using the generated names rather than numeric literals. The visible conventions are:

- `*_SHIFT` constants give the least-significant bit position for a field.
- `*_MASK` constants give the complete field bitmask, usually with an `L` suffix.
- One-bit fields have identical shift and single-bit mask semantics; multi-bit fields reserve packed ranges such as `DB_DEBUG__FORCE_Z_MODE_MASK`, `GB_ADDR_CONFIG__NUM_SHADER_ENGINES_MASK`, and `SPI_SHADER_PGM_RSRC1_PS__FLOAT_MODE_MASK`.
- Full-register payload fields use `0xFFFFFFFFL`, for example `TA_SCRATCH__SCRATCH_MASK`, many `SPI_SHADER_USER_DATA_*__DATA_MASK` entries, shader program address low registers, and RAS signature registers.
- High address fragments are narrower, for example `SPI_SHADER_PGM_HI_ES__MEM_BASE_MASK`, `DB_Z_READ_BASE_HI__BASE_HI_MASK`, and related `*_HI` base macros.

Important macro families in this chunk:

- TA texture-address auxiliary/status controls: tail of `TA_CNTL_AUX`, plus `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH`.
- DB/RBDEC debug and flow controls: `DB_DEBUG`, `DB_DEBUG2` through `DB_DEBUG7`, `DB_EXCEPTION_CONTROL`, `DB_MEM_CONFIG`, `DB_ARB_CONFIG`, FIFO/watermark/credit registers, DFD indirect select/data, summarizer timeouts, FGCg clock overrides, backend disable, and GB address/backend map identifiers.
- CB backend controls: `CB_HW_CONTROL`, `_1`, `_2`, `_3`, `_4`, memory arbiter, SRAM override, and cache evict point controls.
- RMI and UTCL1 bridge controls/status: general control/status, subblock status, xbar config and arbiters, demux controls, UTCL1 invalidate/perf/fault controls, TCIW formatters, scoreboard controls/statuses, RMI clock controls, GLX CID map, XNACK debug, spare/redundancy fields.
- UTCL1 local controls: bypass/force-range invalidation in `UTCL1_CTRL_1`, hash control, address-logging fields, and status counters/flags.
- SPI shader-stage programming: PS, GS/ES, and HS/LS checksum, program address, resource, user-data, request-control, output-config, accumulator, meshlet, and late allocation/throttle fields.
- SPI front-end controls: arbiter priorities/cycles, pipe percentage allocation for graphics/HP3D/CS queues, VMID accumulator/debug controls, compute queue reset, wavefront context save, and save/restore status.
- TCP watchpoints: address high/low and control fields for watchpoints 0 through 3.
- RAS signatures: signature control/mask and unit signatures for SX, DB, PA, SC, SPI, CB, BCI, and GE.
- Context DB controls: render control, depth view, render overrides, depth/stencil surface info and base addresses, GL1 interface, temporal hints, depth bounds, count control, viewport control, VRS center location, and the beginning of shader depth/stencil interaction control.

## Control Flow

There is no executable control flow. The effective flow is compile-time substitution:

1. Client code includes the generated register address header and this mask header.
2. Client code selects a register macro from an address header and field macros from this header.
3. Values are shifted and masked before being written to MMIO/register packets, or masked and shifted after reads to decode hardware state.

Within the file itself, ordering is linear and grouped by address block, then register, then fields. For each register, the chunk typically lists all `SHIFT` definitions first, followed by all `MASK` definitions. This ordering is important for generated-diff review and for humans comparing fields against hardware specs, but C compilation does not depend on the order except that names must be unique before use by downstream code.

## State Model

The header does not own mutable software state. It describes hardware state layout:

- DB/CB/GB macros model render backend, depth/stencil, compression, cache, clock-gating, arbitration, and debug state.
- RMI/UTCL1 macros model request routing, invalidation, XNACK/fault status, scoreboard flush tracking, and memory-interface behavior.
- SPI shader macros model shader program resource state: program base addresses, SGPR/VGPR counts, scratch/trap/exception flags, LDS/shared VGPR sizing, CU masks, wave limits, user SGPR data, meshlet dimensions, and request scheduling.
- TCP watchpoint macros model debug watch address and mode/control state.
- RAS macros model error-signature collection state.

Because this is a mask file, state validity depends on external register programming code using the right value encodings for each bit range. The macros identify field positions but do not encode enums, legal value ranges beyond bit width, sequencing requirements, or hardware-side dependencies.

## Dependencies

Compile-time dependencies are minimal:

- C preprocessor support for `#define`.
- Consumers that know the paired register address names, usually from adjacent generated GC 12.0.0 register offset/address headers.
- AMDGPU register helper macros/functions elsewhere in the driver, such as field preparation, read-modify-write, packet emission, or debug decode helpers.

Semantic dependencies are external to this chunk:

- The GC 12.0.0 hardware register specification that generated these field positions.
- Matching address definitions for registers named here. This chunk only defines field masks/shifts, not register addresses.
- Cross-stage shader setup code that must keep PS, GS/ES, and HS/LS resource fields consistent with compiler-produced shader metadata.
- Render/depth setup code that must keep DB/CB surface, compression, sample count, swizzle mode, VRS, and shader export controls consistent.
- VM/fault-handling code that must use RMI/UTCL1 invalidation, XNACK, and scoreboard fields with the correct ordering around VMID changes and flush completion.

## Risks

- The line range begins mid-register at `TA_CNTL_AUX`; earlier `TA_CNTL_AUX` fields are outside this chunk. A merged report must reconstruct that register from previous chunk content.
- The line range ends mid-area after `DB_SHADER_CONTROL`; the following `DB_DEPTH_CONTROL` register starts outside this chunk. Context DB coverage is therefore incomplete here.
- Any single-bit drift in generated masks can cause silent hardware misprogramming. The macros do not self-check that each mask aligns with its shift.
- Several fields are named `RESERVED`, `SPARE`, or debug/override/disable fields. These are high-risk for normal driver code because setting them without hardware guidance can change undocumented behavior.
- Many full-width data fields share the same shape, especially `SPI_SHADER_USER_DATA_*` and RAS signature registers. Mechanical generation makes them easy to consume uniformly, but also easy to accidentally index into the wrong shader stage or register family.
- Similar register families exist with small suffix differences, such as `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_1`, `GB_ADDR_CONFIG_READ`, `SPI_SHADER_REQ_CTRL_PS`, `SPI_SHADER_REQ_CTRL_ESGS`, and `SPI_SHADER_REQ_CTRL_LSHS`. Call sites must choose the generation- and stage-specific register intentionally.
- Address high/low base fields expose only layout, not alignment or address-space rules. Base addresses such as DB Z/stencil read/write bases and SPI program/user-data bases need external validation.
- RMI/UTCL1 invalidation, scoreboard, and XNACK fields describe synchronization/fault state, but this header does not encode the required wait/poll/ack sequence.

## Unresolved Cross-Chunk References

- Earlier chunk needed for the beginning of `TA_CNTL_AUX`, including the register comment and initial field definitions before line 25212.
- Later chunk needed for `DB_DEPTH_CONTROL` and subsequent context DB state that follows `DB_SHADER_CONTROL`.
- Paired address/offset definitions are outside this source file or elsewhere in the generated ASIC register include tree; this chunk cannot map masks to numeric register addresses.
- Enum value meanings for multi-bit fields such as depth compare functions, swizzle modes, compression modes, arbitration modes, shader float modes, and request throttling modes are not defined here.
- Runtime users are not visible in this chunk. To assess actual call-site behavior, search the AMDGPU driver for representative macro names such as `DB_RENDER_CONTROL__DEPTH_CLEAR_ENABLE_MASK`, `SPI_SHADER_PGM_RSRC1_PS__VGPRS_MASK`, `RMI_UTCL1_CNTL1__REG_INV_TOGGLE_MASK`, and `GB_ADDR_CONFIG__NUM_PIPES_MASK`.
