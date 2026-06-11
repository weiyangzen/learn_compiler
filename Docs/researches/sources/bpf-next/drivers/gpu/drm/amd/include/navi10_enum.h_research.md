# Research: sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h/chunk-11ab1c1d0ff4-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h/chunk-11ab1c1d0ff4-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h/chunk-11ab1c1d0ff4-00003-of-00004_research.md` |
| 4 | 786432-900762 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h/chunk-11ab1c1d0ff4-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-11ab1c1d0ff4-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`

**Purpose:** Hardware enumeration header for AMD Navi10 DRM/display/GPU register programming. This chunk is a generated-style C header made almost entirely of `typedef enum` definitions mapping symbolic names to exact register-field encodings. The values are hardware ABI: callers write these constants into register fields or compare readback values against them.

**Important symbols/configuration:** The header guard is `_navi10_ENUM_HEADER`. Under `!_DRIVER_BUILD` and `!GL_ZERO`, it defines OpenGL-style blend aliases such as `GL__ZERO`, `GL__ONE`, and `GL__SRC_ALPHA` to `BLEND_*` constants; those `BLEND_*` names are external dependencies not defined in this chunk. The visible enums cover many hardware blocks: `GDS_PERFCOUNT_SELECT`, cache/request/fault policy enums, display conversion/cursor/scaler/color-management enums, HUBP/HUBPREQ/HUBPRET surface and tiling enums, MPC/MPCC blending and CRC enums, OTG timing/interrupt/CRC/sync enums, DMCUB/IHC/DMU/DCCG clock/timer enums, HPD/DP/DIG/DP_AUX/DOUT_I2C link and sideband-control enums, plus DIO/DCIO power, mux, backlight, genlock, and PHY selection enums.

**Dependencies:** This chunk has no includes and depends on consumers already knowing the register fields these values target. The optional `GL__*` aliases depend on `BLEND_*` macros being visible. Since C enum constants live in the global namespace, all enumerator names must coexist with other AMD register headers and any included graphics headers.

**Integration role:** This file is a low-level symbolic layer between driver code and Navi10 hardware registers. It likely pairs with register-offset/mask headers so code can write readable constants like `DP_PIXEL_ENCODING_YCBCR420`, `HUBP_DISABLED`, `OTG_CRC_CNTL_OTG_CRC_EN_TRUE`, or `DOUT_I2C_CONTROL_START_TRANSFER` instead of raw numeric field values.

**Risks:** Numeric values must not be renumbered, normalized, or “cleaned up”; gaps and reserved values are meaningful hardware encodings. Several visible names contain apparent typos, including `DIGTIAL`, `RAED`, `DSIABLE`, `PROGRASSIVE`, `DEFAULT_PAHSE`, `RESETET`, `ATTAMPS`, and `ONE_SHADER_ENGIN`; these are part of the exported C symbol surface and changing them would break users. Many enums use generic enumerators such as `SIGNED`, `UNSIGNED`, `ENABLE_THE_FEATURE`, `INT_LEVEL`, and `INT_PULSE`, increasing collision risk in broad include contexts. This chunk ends mid-definition at `typedef e`, so the provided slice is not a standalone compilable header.

**Study notes:** Treat each enum as a register-field vocabulary, not as normal application-domain modeling. Pay attention to block prefixes: similarly named concepts recur across OTG, OPP, MPC, DP, DIG, and AUX with distinct encodings. Boolean-looking fields often use inverted semantics, for example disable bits where `0` means enabled and `1` means disabled. For compiler or ABI research, this file is useful as a large example of generated C enums with fixed integer constants, global enumerator pollution, conditional macro aliases, reserved encodings, and hardware-facing names that must remain stable despite spelling defects.

### Chunk 2: `chunk-11ab1c1d0ff4-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`

This chunk is a large generated-style hardware enum header for AMD Navi10 DRM/GPU support. It defines register field values for many display, audio, graphics, memory, shader, and performance-counter blocks. The visible content is declaration-only: `typedef enum ...` constants and some `#define` numeric constants. There is no executable logic.

Important symbol groups visible:

- `DCIO_*` / `DCIOCHIP_*`: display I/O control values for external vsync muxing/masking, soft resets, DPHY lane select, DPCS interrupt controls, GPU timer read selects, impedance calibration, HPD, AUX/I2C pad modes, GPIO masking/driving, clock source selection, AUX/I2C analog tuning, and receiver selection.
- `AZ*`: Azalia/HDA controller, endpoint, stream, codec converter, pin control, DMA, CORB/RIRB, unsolicited response, stream format, mute, multichannel, HBR, widget capability, and memory power control enums.
- `DSCC`, `DSCCIF`, `DSC_TOP`: display stream compression configuration, versioning, line buffer depth, bits-per-component, enable flags, pixel format, memory power, and clock/test mux values.
- `CNV` / `WBSCL`: writeback/capture/scaler controls, stereo/interlaced/crop/capture modes, CRC controls, scaler coefficient RAM addressing, tap/phase/filter selection, overflow/host conflict interrupt handling, and outside-pixel strategy.
- `DPCSRX`, `DPCSTX`, `RDPCSTX`: DisplayPort PCS receiver/transmitter, DVI link mode, RDPCS resets, FIFO enables, clock gating, SRAM power state, PHY reference/rate/width/divider selections, DP-alt interrupt controls, and test clock muxing.
- `CB`: color buffer modes, blend factors/functions, CMASK codes, memory arbitration, source formats, and a very large `CBPerfSel` performance-event selector table.
- `TC` and `GL2`: texture/cache operation encodings, atomic op variants, NACK/fault reasons, and client IDs. These values appear ABI-like because opcode numeric values are explicitly assigned.
- `SPI`: shader processor interpolation/sample/fog/pnt-sprite formats, shader export formats, clock-gating modes, load-balancing wave selection, and a large `SPI_PERFCNT_SEL` selector list.
- `SQ`: texture sampler/resource format enums, shader wave types, SQ/SQC/SQG performance selector values, trap/thread-trace/debug command modes, exception bits, wait counter bit partitions, shader memory modes, EDC/FUE controls, and indirect register partition constants.
- `COMP`, `GE`, `GB`, `GLX`: compute data/control widths, geometry/VGT primitive/event/index/topology/stage controls, GE perf counters, draw command source/type values, EDC mode, and cache/perf selector enums.

Dependencies are minimal at this chunk level: it relies only on C enum and preprocessor syntax. It is likely consumed by other AMDGPU DRM register programming code that writes these numeric constants into MMIO/register fields, packet encoders, debug/perf tooling, or generated register access layers. The explicit assigned values are the core integration surface.

Risks and caveats:

- The chunk begins mid-declaration: `num DCIO_DIO_OTG_EXT_VSYNC_MUX {`, so the complete file context is unavailable and the first enum may be truncated from an original `typedef enum`.
- Many names contain apparent typos or generated spellings, such as `MASIK`, `STEAM`, `SLAVER`, `CAPABLILITY`, `PROCESING`, `DENROM`. These should not be “cleaned up” casually because downstream code may depend on exact symbol names.
- Several enums encode reserved or duplicate values. Treat reserved entries as hardware-defined encodings, not dead code.
- Numeric assignments are ABI/register-contract data. Reordering, renumbering, or deduplicating constants would be unsafe.
- Some generic names such as `ENABLE_ENUM`, `POWER_STATE_ENUM`, `BlendOp`, and `SourceFormat` are globally visible C identifiers and can collide if this header is included broadly.

Study notes: read this file as a hardware register dictionary, not an abstraction layer. The most useful way to understand a symbol is to search for its exact enum type or enumerator in register programming code and identify which register field consumes the value. For compiler or binary-tooling study, the `SQ`, `SPI`, `TC`, `GL2`, `CB`, and `GE/VGT_EVENT_TYPE` sections are especially relevant because they expose shader execution, cache operation, performance-counter, primitive, and event encodings.

### Chunk 3: `chunk-11ab1c1d0ff4-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`

**Purpose:** This chunk is a hardware-enumeration header for AMD Navi10 GPU blocks. It defines numeric encodings used when programming registers, performance counters, cache policies, texture/resource descriptors, raster/binning controls, depth/stencil state, address-library tiling modes, and command processor/perfmon state.

**Important symbols/configuration:** Major visible enum groups include `GL1CG_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `GL2C_PERF_SEL`, `GL2A_PERF_SEL`, `GRBM_PERF_SEL`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, `CPC_PERFCOUNT_SEL`, `SX_PERFCOUNTER_VALS`, DB `PerfCounter_Vals`, `PH_PERFCNT_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, `RMIPerfSel`, `GCRPerfSel`, `UTCL1PerfSel`, and `SDMA_PERF_SEL`. Smaller state/config enums cover cache policy, sampler/texture state, vertex fetch state, raster routing, binning, DB force/Z/stencil behavior, CP ring/pipe/ME IDs, and ADDRLIB swizzle/array/tile configuration. The chunk also defines constants such as `SEM_*`, `IQ_*`, `VMID_SZ`, and register address-space ranges like `CONFIG_SPACE_START/END`, `UCONFIG_SPACE_START/END`, `CONTEXT_SPACE_START/END`.

**Dependencies:** No includes or external types are visible in this chunk. The values are plain C `typedef enum` and `#define` constants, so consumers depend on exact integer encodings matching Navi10 hardware register fields.

**Integration role:** This header is likely consumed by AMDGPU register-programming code, performance-monitor setup, packet construction, surface/address calculations, and debug/perf tooling. The enum names encode GPU block ownership: TP/TA/TD/TCP, GL2C/GL2A, GRBM, CP, SX, DB, PA/SC/SU/PH, RMI, PMM/GCR, UTCL1, SDMA, and ADDRLIB.

**Risks:** Numeric values are ABI/hardware-contract data; renumbering, removing reserved entries, or “cleaning up” typo-like names such as `CPF_PERF_SEL_CSF_BUSY_FOR_FECTHINC_STATE` would break register programming or diagnostics. Several enums are very large and have sparse or reserved ranges, so table generation/parsing must preserve explicit values. Generic enum names like `PerfCounter_Vals`, `ForceControl`, `ArrayMode`, and short enumerators like `STALL` may collide if included broadly. This chunk starts and ends mid-file, so surrounding include guards, preceding enum members, and the completion of `ColorTransform` are not visible.

**Study notes:** Treat this file as generated or hardware-spec-derived data, not hand-designed application logic. Read enum prefixes as the block and register field context. When using these constants, cross-check the target register field width and block-specific perf-counter selector register; many values are selectors rather than bit masks. For ADDRLIB enums, values describe memory layout/swizzle encodings and must stay consistent with surface metadata and command submission paths.

### Chunk 4: `chunk-11ab1c1d0ff4-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/navi10_enum.h`

Partial view of a generated/packed AMD Navi10 GPU enum header. This chunk defines hardware-facing numeric constants for graphics formats, tiling, interrupt handling, semaphore performance counters, SMUIO ROM signature, UVD/EFC pixel formats, and UVD firmware commands. The values are ABI/register relevant: callers likely write these exact integers into GPU registers, command packets, descriptors, or firmware-facing structures.

Important symbols include render/depth state enums such as `CompareRef`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `ColorFormat`, and `SurfaceFormat`. Texture/buffer/image descriptor encodings are covered by `BUF_FMT`, `IMG_FMT`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`. Tiling and memory-layout enums include `TileType`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `MacroTileAspect`, and related `CONFIG_*` enums.

The interrupt-handler section is large and hardware-specific. `IH_PERF_SEL` enumerates performance counter sources for IH rings, overflows, pointer wraps, writebacks, client interrupts, virtual-function-specific events, drain drops, and load-rptr events. Supporting IH configuration enums include `IH_CLIENT_TYPE`, `IH_RING_ID`, `IH_VF_RB_SELECT`, and `IH_INTERFACE_TYPE`.

`SEM_PERF_SEL` defines semaphore/performance mux selections for request, wait, poll-wait, memory-controller, and ATC events. `ROM_SIGNATURE` is a fixed `0x0000aa55` value. `EFC_SURFACE_PIXEL_FORMAT` lists video/display pixel formats, including RGB(A), YCrCb/CbCr planar and packed formats, 10/12/16-bit variants, mono formats, and float/fixed formats. `UVDFirmwareCommand` defines command IDs for UVD firmware communication, such as fence, trap, decoded/display/bitstream addresses, pitch, tiling, and bitstream size. `IP_USB_PD_REVISION_ID` is defined as `0`.

Dependencies are purely C-preprocessor/C enum level in this visible chunk: no includes, functions, structs, or external symbols appear here. Integration is by inclusion into AMD DRM driver code that needs stable symbolic names for Navi10 hardware encodings.

Main risks are value drift and namespace collision. These enum values must not be renumbered, compacted, or “cleaned up”; reserved holes and duplicated-looking format families preserve hardware encodings. The unscoped C enum names are globally visible after inclusion, so adding generic names could collide with other headers. Study this as a register/descriptor dictionary rather than ordinary application logic: the names document bitfield payload values, and the numeric literals are the contract.
