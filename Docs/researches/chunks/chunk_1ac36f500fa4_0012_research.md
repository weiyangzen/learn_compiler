# Chunk Research: chunk_1ac36f500fa4_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 27648-30195

## Scope

This chunk is a generated AMD GC 12.1.0 shift/mask header segment. It contains only C preprocessor `#define` constants for register bitfield shifts and masks; it defines no functions, structs, enums, storage, include guards, or executable statements.

The range starts in the middle of `SPI_SHADER_PGM_RSRC1_HS`, with the visible tail of its mask definitions, then covers shader, SPI arbitration, TCP watchpoint, DB depth/stencil, PA/SC viewport and rasterization, VRS, color blend, clipping, viewport transform, pixel-shader input, and pixel-shader interpolation/export-format fields. It ends after the complete `SPI_PS_INPUT_CNTL_23` field masks; `SPI_PS_INPUT_CNTL_24` begins on the next source line outside this chunk.

Visible address-block comments divide the chunk into:

- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_spipdec`
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_tcpdec`
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_gfxdec0`

Within the requested line window there are 2,139 `#define` lines and 400 visible register-comment groups.

## APIs And Macro Surface

The public API surface is macro-only. Each register field is exposed through the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with register offsets from `gc_12_1_0_offset.h` and AMDGPU register helper macros to compose, update, or extract MMIO bitfields.

Major visible macro families include:

- Hull/local shader state: tail masks for `SPI_SHADER_PGM_RSRC1_HS`, complete `SPI_SHADER_PGM_RSRC2_HS`, `SPI_SHADER_USER_DATA_HS_0` through `_31`, `SPI_SHADER_REQ_CTRL_LSHS`, and `SPI_SHADER_USER_ACCUM_LSHS_0` through `_3`.
- SPI arbitration and workload controls: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_0/1`, `SPI_WCL_PIPE_PERCENT_*`, per-VMID controls, compute queue reset, wavefront context-save, save/restore status, and DIDT configuration/type mask fields.
- TCP watchpoints: `TCP_WATCH0` through `TCP_WATCH3` address high/low and control fields for VMID, mode, mask, and validity.
- DB depth/stencil and shader export controls: `DB_RENDER_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, `DB_Z_INFO`, `DB_STENCIL_INFO`, depth/stencil read/write bases, GL1/cache temporal controls, depth bounds, count controls, VRS center locations, `DB_SHADER_CONTROL`, `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, alpha-to-mask, stencil reference/op/read/write masks, and blend constant registers.
- PA/SC viewport, scissor, clip, and rasterization controls: `PA_SC_VPORT_[0-15]_{TL,BR}`, screen/window/generic/viewport scissors, clip rectangles, edge rules, hardware screen offset, user clip planes `PA_CL_UCP_[0-5]_[XYZW]`, programmable near clip Z, raster config, tile steering override, cliprect extension, VRS override/rate/feedback surface controls, and screen extent controls.
- Viewport transform state: global and per-viewport `PA_CL_VPORT_{X,Y,Z}{SCALE,OFFSET}` and `PA_SC_VPORT_ZMIN/ZMAX_0` through `_15` field masks.
- Pixel shader input and interpolation/export state: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, shader index/position/Z/color export format registers, barycentric controls, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, and `SPI_PS_INPUT_CNTL_0` through `_23`.

Many registers are single-field full-width data registers using `DATA_REGISTER`, `VPORT_*`, `BLEND_*`, `BASE_256B`, or `ADDRESS` masks of `0xFFFFFFFFL`. Multi-field control registers use packed masks that describe bit placement only, not valid enumerant values.

## Control Flow

There is no runtime control flow in this chunk. The constants support external control flow in AMDGPU and KFD code that programs GC 12.1 hardware registers.

The implied consuming flow is:

1. A GC 12.1 source file includes `gc_12_1_0_offset.h` and this `gc_12_1_0_sh_mask.h` header.
2. Register helper macros paste or reference a register name to obtain the address macro and the matching `__SHIFT`/`_MASK` field constants.
3. Driver code builds bitfield values by shifting input values and masking them, or extracts hardware state by masking and shifting register reads.
4. The resulting register values are written through MMIO helpers such as SOC/IP register read/write/update paths.

The grouping reveals several hardware programming sequences, although this header does not implement them: shader resource and user SGPR setup, SPI request throttling/arbitration, watchpoint configuration, DB depth/stencil and export state programming, viewport/scissor/raster setup, VRS surface setup, and pixel-shader input interpolation table setup.

## State Represented

The chunk represents bit layout for hardware register state, not C storage:

- Shader state: HS resource sizing, scratch enablement, SGPR/user-data count, trap/exceptions, LDS/shared VGPR settings, shader user-data payload registers, and LSHS request throttling/user accumulation fields.
- Scheduling and debug state: SPI arbitration priority/duration, workload-control percentages, VMID debug controls, compute queue reset, context-save status, DIDT enablement, and TCP watchpoint address/control state.
- Depth/stencil state: render control/override bits, depth/stencil surface formats and base addresses, hierarchical and compression behavior, depth bounds, sample/count controls, stencil ref/op masks, alpha-to-mask, EQAA, and shader depth/export behavior.
- Raster and viewport state: screen/window/viewport scissors, clip rectangles, edge rules, raster configuration, tile steering, VRS controls and surface base/size information, user clip planes, programmable clip Z, viewport scale/offset values, and Z min/max ranges for 16 viewports.
- Pixel shader interface state: PS input enable/address bits, barycentric/interpolation controls, export format packing, and 24 visible PS input control entries with offset/default/flat-shade/primitive-attribute/FP16/validity fields.

The header does not encode access permissions, reset values, valid enum values, write-one-to-clear behavior, or read-only versus writable status. Names such as `*_STATUS`, `*_RESET`, `*_BASE`, `*_ENABLE`, `*_MASK`, `*_VALID`, and `RESERVED_FIELD_*` imply semantics that must be confirmed in register documentation or consuming code.

## Dependencies

- Matching register addresses are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`.
- Visible consumers include `amdgpu/gfx_v12_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdkfd/kfd_mqd_manager_v12_1.c`, and `amdkfd/kfd_device_queue_manager_v12_1.c`.
- Register access depends on the AMDGPU/KFD MMIO helper layer and generated bitfield helpers/macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- Correctness depends on the external ASIC register specification or generator input used to produce both the offset header and this shift/mask header.
- Adjacent chunks are needed for source-contiguous register definitions because this requested range begins after the first `SPI_SHADER_PGM_RSRC1_HS` shift definitions and before later `SPI_PS_INPUT_CNTL_*` entries.

## Risks And Invariants

- The primary invariant is exact bit placement. A single incorrect shift or mask can compile cleanly while causing the driver to program the wrong hardware bits.
- Shift and mask pairs must stay synchronized. A correct-looking mask with a stale shift, or the inverse, will corrupt field composition and extraction.
- Token-pasting consumers rely on exact macro spelling. Renaming fields, changing instance numbers, or altering suffix order breaks compilation or register-table generation.
- Repeated register families are mechanically regular but not always identical. For example `SPI_PS_INPUT_CNTL_0` through `_19` include point-sprite texture fields, while `_20` through `_23` omit those visible `PT_SPRITE_TEX` fields. A report or refactor that assumes every PS input control slot has identical fields would be wrong.
- The 16-viewport blocks and 16 scissor blocks are highly repetitive. Copy/paste or generator errors in an instance suffix would compile but program the wrong viewport/scissor slot.
- Reserved-field masks are exposed like normal fields. Consumers must preserve or avoid reserved bits according to hardware rules; this header alone does not state those rules.
- Full-width floating-point/data fields such as viewport transforms, blend constants, depth bounds, and user clip planes have `0xFFFFFFFFL` masks. The header provides bit coverage only and does not indicate numeric encoding, NaN handling, signedness, or fixed versus float interpretation.
- Base-address split fields such as `*_BASE` plus `*_BASE_EXT`/`*_BASE_HI` require external address-width handling. This chunk gives the low/high field positions but not the complete address-composition contract.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `SPI_SHADER_PGM_RSRC1_HS`, including its comment and visible `__SHIFT` definitions before this range.
- Previous chunk: likely contains preceding shader program resource registers and context needed to compare HS field layout with neighboring shader stages.
- Next chunk: starts with `SPI_PS_INPUT_CNTL_24` and is needed to finish the PS input-control array beyond the 24 entries visible here.
- Next chunk: needed to determine whether later PS input controls continue the reduced `_20` through `_23` field shape or introduce further variants.
- External offset header: required to map every visible field group to concrete register addresses.
- External consumers: required to determine which fields are actively programmed for GC 12.1 and which are generated but unused, debug-only, reserved, or hardware-validation-only.
