# Chunk Research: chunk_e8a0338aed7b_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 20402-22764

## Scope

This chunk is the closing portion of the generated Navi10 enum header. It starts in the middle of `ColorTransform`, at the `ABGR_TO_A_BG_G_RB` and `BGRA_TO_BG_G_RB_A` enumerators, then defines graphics/depth/color/surface format enums, tiling/addressing enums, buffer/image format enums, IH and SEM performance selector enums, SMUIO/UVD constants, and the final include-guard terminator for `_navi10_ENUM_HEADER`.

The range is data-only C header content. It contains no functions, structs, inline helpers, executable statements, or runtime branching. Within the requested lines there are 47 visible `typedef enum` starts, 1,994 visible enumerator assignments, and two `#define` constants.

## APIs And Data Defined

- The public API is a set of named enum types and integer constants used by AMDGPU/Navi10 register programming code. Consumers include several AMDGPU files that directly include `navi10_enum.h`, such as `gmc_v10_0.c`, `gfx_v10_0.c`, `gfxhub_v2_0.c`, `mmhub_v2_0.c`, and related later hub variants.
- The chunk begins with a partial `ColorTransform` tail at lines 20402-20404. The enum opener and `DCC_CT_AUTO`/`DCC_CT_NONE` values are outside this chunk.
- Depth/color/render state enums at lines 20410-20674 define values for compare functions, read width, depth/stencil/Z formats, CMASK clear/expanded modes, color export formats, render target formats, surface formats, FMASK number formats, and packed N-in-16 number formats.
- Tiling and surface-layout enums at lines 20680-20885 define tile type, display vs non-display micro-tiling order, micro-tile mode, tile split, sample split, pipe configuration, shader-engine enable, bank counts and dimensions, macro-tile aspect, pipe/bank/group/row tiling, bank-swap byte size, and sample-split byte size.
- Surface interpretation enums at lines 20891-20920 define numeric interpretation (`SurfaceNumber`), component swizzle order (`SurfaceSwap`), and rounding mode (`RoundMode`).
- `BUF_FMT` at lines 20926-21055 defines packed buffer data+numeric formats from invalid through scalar/vector integer, normalized, scaled, and float formats, then explicitly reserves values `0x4e` through `0x7f`.
- `IMG_FMT` at lines 21061-21492 is the large image-format counterpart. It includes base scalar/vector formats, packed formats, depth/stencil-like formats, compressed BC formats, FMASK encodings, multimedia formats, and a large reserved range through `IMG_FMT_RESERVED_511`.
- `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT` at lines 21498-21677 split the combined buffer/image format concepts into separate data-shape and numeric-interpretation enums. `IMG_DATA_FORMAT` includes BC compression, FMASK, multimedia, and reserved slots; `IMG_NUM_FORMAT` extends the buffer numeric set with SRGB and unsigned-biased variants.
- The IH section starts at line 21679. `IH_PERF_SEL` at lines 21687-22406 is a large interrupt-handler performance counter selector enum covering global idle/full/overflow/stall events, ring-buffer events for RB0/RB1/RB2, many SR-IOV VF-specific ring events, client interrupt valid/drop events, writeback/load pointer events, and related internal IH signals. Smaller IH enums define client type, ring id, VF ring-buffer selection policy, and legacy vs register-write interface mode.
- The SEM section at lines 22450-22634 defines `SEM_PERF_SEL`, a semaphore/performance selector enum for request signals, request waits, offload engine waits, poll waits, memory-controller read/write events, and ATC request/return/XNACK/invalidation events.
- The SMUIO section defines `ROM_SIGNATURE` as `0x0000aa55` at line 22644.
- The UVD_EFC section defines `EFC_SURFACE_PIXEL_FORMAT` at lines 22654-22729, covering RGB/BGR/ARGB/RGBA formats, YCrCb/CbCr formats, 10/12/16-bit MSB/LSB variants, planar 4:2:0, packed 4:2:2, fixed/float RGB variants, and monochrome formats.
- The UVD section defines `UVDFirmwareCommand` at lines 22739-22751, with command selectors for fence/trap, decoded/macroblock/IT/display addresses, end-of-decode, display pitch/tiling, and bitstream address/size.
- The I2C_4_ section defines `IP_USB_PD_REVISION_ID` as `0x00000000` at line 22761, followed by the closing `#endif` at line 22763.

## Control Flow

There is no chunk-local control flow. The enums are compile-time symbolic constants that later C code writes into hardware register fields, command packets, firmware messages, or performance-counter selector fields.

The typical consuming flow is:

1. An AMDGPU source file includes `navi10_enum.h` alongside Navi10 register offset and mask headers.
2. Driver initialization or runtime paths choose one of these symbolic constants based on ASIC setup, format selection, tiling mode, ring setup, performance counter configuration, interrupt handling mode, or media command construction.
3. The chosen enum value is shifted/masked into a register field, command word, firmware command buffer, or debug/performance selector.
4. Hardware interprets the numeric value according to the Navi10 register specification.

This means the chunk influences control flow indirectly. A wrong enum value can make a later branch appear correct in C while programming a different hardware format, surface layout, interrupt source, or performance counter event.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants are ABI-like data contracts between the driver and Navi10 hardware blocks.
- Graphics state affected by consumers includes depth/stencil compare behavior, Z/stencil storage format, render-target export packing, color buffer format, FMASK/CMASK handling, buffer and image view formats, numeric interpretation, swizzles, and rounding behavior.
- Memory-layout state affected by consumers includes tile type, micro-tiling mode, tile split, sample split, pipe configuration, bank geometry, macro-tile aspect, row tiling, bank swap, and sample split bytes.
- Interrupt-handler state affected by consumers includes IH client/ring classification, VF ring-buffer routing, interface mode, and performance monitor event selection for PF/VF ring-buffer conditions.
- Semaphore/performance-monitor state affected by consumers includes request/wait/offload/poll signals, MC read/write event selection, and ATC event selection.
- Media/firmware state affected by consumers includes EFC surface pixel format selection, UVD firmware command word interpretation, ROM signature matching, and USB-PD revision-id constant use.

## Dependencies

- The surrounding header context is required for syntactic completeness: the file-level include guard opens near the top of `navi10_enum.h`, and this chunk closes it at line 22763.
- The `ColorTransform` enum is not complete in this chunk; its `typedef enum ColorTransform {` opener and first two values are at lines 20399-20401.
- Register offsets and bit masks are defined in neighboring generated Navi10 headers, not here. These enum constants are meaningful when paired with `*_offset.h` and `*_sh_mask.h` definitions that identify the fields receiving these values.
- AMDGPU IP implementations include this header directly for Navi10-family programming, including graphics, GMC, GFXHUB, MMHUB, and ATHUB source files.
- Several enum families mirror concepts found in other generated AMD enum headers, such as `soc24_enum.h` and older `asic_reg/*/*_enum.h` files. Similar names do not prove cross-ASIC numeric compatibility; Navi10 values here remain the local contract.

## Risks And Invariants

- Numeric values are hardware contracts. Renumbering, sorting, or deleting apparently reserved entries can silently program the wrong register field value.
- Reserved enumerators are intentional placeholders. They preserve field-width coverage and documented holes; cleanup tools must not collapse them.
- The chunk starts mid-enum. Any per-chunk parser that expects every `}` to have a visible `typedef enum` opener will flag `ColorTransform` incorrectly unless it accounts for the previous chunk.
- `BUF_FMT` and `IMG_FMT` are similar but not interchangeable. `IMG_FMT` has a much wider value space and includes image-only compressed, FMASK, multimedia, and reserved entries.
- Split data/numeric enums (`BUF_DATA_FORMAT` plus `BUF_NUM_FORMAT`, `IMG_DATA_FORMAT` plus `IMG_NUM_FORMAT`) are not equivalent to combined `BUF_FMT`/`IMG_FMT` values. Mixing those APIs would compile as integers but produce wrong hardware programming.
- IH and SEM performance selector enums are large contiguous selector tables. Off-by-one errors in generated values are hard to detect by type checking because the enum type is normally represented as an integer.
- Many IH values are patterned by ring buffer and VF index. Copy/paste changes can compile while shifting a selector from PF to VF, RB0 to RB1/RB2, or full/overflow/writeback/load-pointer event classes.
- EFC pixel formats encode component order, bit depth, packing, planar/packed layout, and MSB/LSB interpretation in names. Similar-looking constants such as `EFC_Y8_CrCb88_420_PLANAR` and `EFC_Y8_CbCr88_420_PLANAR` must not be normalized by name-only tooling.
- The closing `#endif` belongs to the file-level `_navi10_ENUM_HEADER` guard. Removing or moving it affects all earlier chunks of the header, not only this tail chunk.

## Unresolved Cross-Chunk References

- Lines 20399-20401 from the previous chunk are required to see the full `ColorTransform` enum.
- The include guard opening, license, `_DRIVER_BUILD`/`GL__*` compatibility aliases, and all earlier enum sections are outside this chunk.
- The exact register fields that consume each enum value are in generated offset/mask headers and AMDGPU implementation files outside this requested range.
- The hardware documentation or generator source that explains why particular values are reserved, aliased, or grouped is not visible in this chunk.
- No chunk-local evidence shows which constants are still actively used versus retained for generated completeness; that requires cross-file use analysis outside this range.
