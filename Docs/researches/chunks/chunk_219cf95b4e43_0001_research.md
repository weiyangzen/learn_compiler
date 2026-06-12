# Chunk Research: chunk_219cf95b4e43_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 1-2338

## Scope and Role

This chunk is the opening portion of the AMDGPU MMHUB 9.1 register shift/mask header. It contains the license block, include guard `_mmhub_9_1_SH_MASK_HEADER`, and most of the first address block, `mmhub_dagbdec`, through `DAGB0_WR_VC7_CNTL`.

The file is a generated-style hardware register description rather than executable C. Its public surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These constants define bit positions and bit masks for MMHUB DAGB read/write client arbitration, virtual-channel control, credit control, clock-gating override, pending-status, and write-data arbitration registers.

## Visible APIs and Constants

- The visible API is macro-only. There are no functions, structs, enums, static data, or inline helpers in this range.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI31` define identical per-read-client fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read-side global DAGB controls include `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, output max-burst/lazy-timer registers, read clock-control registers, and address-DAGB per-client max-burst/lazy-timer registers.
- `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL` define per-read-virtual-channel fields for `STOR_CREDIT`, `EA_CREDIT`, max/min bandwidth controls, OSD limiting, and max OSD.
- `DAGB0_RD_CNTL_MISC`, `DAGB0_RD_TLB_CREDIT`, and the `DAGB0_RDCLI_*_PENDING` registers expose pool credits, client IDs, TLB credits, and full-width pending/busy bitmaps.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI31` mirror the read-client macro pattern for write clients.
- Write-side DAGB controls include `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write output max-burst/lazy-timer registers, write clock-control registers, write-address per-client max-burst/lazy-timer registers, `DAGB0_WR_DATA_DAGB`, and write-data per-client max-burst/lazy-timer registers.
- `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL` define the visible write virtual-channel credit, bandwidth, and OSD fields. The chunk ends immediately after the `DAGB0_WR_VC7_CNTL__MAX_OSD_MASK` macro.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- Lines 21-22 begin `_mmhub_9_1_SH_MASK_HEADER`.
- The matching `#endif` is outside this chunk near the end of the full file.

Consumers use these definitions by including this header and the matching offset header, then composing register values with the standard shift/mask idiom: clear a field with `*_MASK`, shift a value by `*__SHIFT`, and OR it into a register write. Read paths use the same masks and shifts to extract field values from MMIO register reads.

## State and Data Model

- This chunk models hardware register layout, not software-owned mutable state.
- State represented by the macros includes DAGB client-to-virtual-channel assignment, urgency thresholds, bandwidth windows and limits, OSD limits, storage/EA/TLB credit pools, GMI level/burst/lazy timing, clock-gating timing and override bits, and pending/busy bitmaps.
- The per-client macros are regular and index-based: 32 read clients and 32 write clients, with packed groups of eight clients in `MAX_BURST[0-3]` and `LAZY_TIMER[0-3]` registers.
- The per-VC macros are regular for eight virtual channels, each with storage credit, EA credit, max/min bandwidth controls, OSD limiter enable, and max OSD fields.
- Mask constants use an `L` suffix and are intended as 32-bit register masks even when the C type of `long` is wider on the build host.

## Dependencies

- The constants depend on the hardware register addresses supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h`; this chunk only defines bit layout within registers.
- In-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v1_0.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`, both of which include the MMHUB 9.1 offset and shift/mask headers.
- The macro naming convention matches other AMDGPU generated headers such as `mmhub_2_0_0_sh_mask.h`, `mmhub_3_0_1_sh_mask.h`, and `mmhub_3_0_2_sh_mask.h`, allowing common register-access helper macros elsewhere in the driver to work across ASIC generations.
- Correct use depends on AMDGPU MMIO helpers and register-address macros outside this file. This header does not provide read/write APIs, validation, field packing helpers, or register reset/default values.

## Risks and Invariants

- The macros are hardware ABI. Any shift or mask change can silently program the wrong DAGB arbitration, credit, clock-gating, or pending-status field.
- The repeated `RDCLI` and `WRCLI` definitions are intentionally identical across clients. Manual edits risk introducing one-off field drift that would be hard to spot in review.
- The read and write halves mostly mirror each other, but the line range is not a semantic module boundary; later write-side miscellaneous, credit, pending, delay, perf, and reserve definitions continue after this chunk.
- A mask without the matching shift, or a shift without the matching mask, would break downstream field composition. In this chunk the visible register groups follow paired `__SHIFT` and `_MASK` definitions.
- Full-width busy masks such as `DAGB0_RDCLI_*_PENDING__BUSY_MASK` cover all 32 bits. Code using signed intermediate types could mis-handle `0xFFFFFFFFL` on some host configurations if it assumes a signed 32-bit value.
- Because this is a preprocessor header, duplicate macro names from including multiple ASIC-generation headers in one translation unit can collide unless include ordering and ASIC-specific compilation boundaries are maintained.
- The chunk has no local type checking. Invalid field values wider than the mask are only constrained if the caller masks or validates them before a register write.

## Unresolved Cross-Chunk References

- `DAGB0_WR_CNTL_MISC` begins at line 2339, immediately after this chunk. Its fields are outside the requested range and should be covered by the next chunk.
- The include guard closure and later address blocks, including the rest of `mmhub_dagbdec` and subsequent MMHUB blocks, are outside this range.
- Register offsets, reset values, allowed field encodings, and high-level programming sequences are not visible here; they must be resolved from the offset header, AMDGPU register access code, hardware documentation, or later/larger research chunks.
- The actual call sites that write or read these fields are outside this header. This chunk can identify the available bit definitions, but not which initialization paths or power-management paths program each DAGB register.
