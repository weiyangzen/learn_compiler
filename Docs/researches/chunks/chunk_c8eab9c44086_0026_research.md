# Chunk Research: chunk_c8eab9c44086_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 61510-61832

## Scope

This chunk is the tail of the generated AMD DCN 3.1.4 shift/mask register-field header. It contains only preprocessor constants and comments; there are no C functions, structs, global variables, inline helpers, or runtime statements in this range.

The range starts in the middle of `ABM3_DC_ABM1_ACE_THRES_34` mask definitions, continues through the remaining ABM3 ABM1 ACE/HG/LS/HGLS/backlight fields, then defines DPIA MU RBBMIF timeout/status fields and HDA Azalia controller/endpoint immediate command fields. The chunk ends with the file's closing `#endif`.

## APIs And Data Defined

The exposed API is a set of `#define` symbols whose names encode register names and hardware bit fields. Each field normally has:

- `...__FIELD__SHIFT`: bit position used when extracting or composing the field.
- `...__FIELD_MASK`: mask used to isolate the field in the register value.

The ABM3 ABM1 portion covers:

- Tail masks for `ABM3_DC_ABM1_ACE_THRES_34`, including ACE master-lock ignore, double-buffer readback, update-pending, and lock bits.
- `ABM3_DC_ABM1_ACE_CNTL_MISC` missed-frame status and clear bits for ACE register writes.
- `ABM3_DC_ABM1_HGLS_REG_READ_PROGRESS` in-progress, missed-frame, and clear bits for HG, LS, and BL register reads.
- `ABM3_DC_ABM1_HG_MISC_CTRL` histogram control fields: bin-count selection, VMAX/fine-mode/bin-width controls, overscan pixel processing, HGLS double-buffer readback, frame-start display selection, update-at-frame-start, master-lock ignore, update-pending, and HGLS lock.
- LS readback/result fields for sum of luma, raw and filtered min/max luma, pixel count, sum-of-luma MSBs, min/max pixel-value thresholds, and min/max pixel-value counts.
- HG/LS sample-rate controls, including enable, frame-counter reset, frame-count value, initial count value on reset, and shared HGLS lock bit.
- HG histogram bin shift flag/index registers and `ABM3_DC_ABM1_HG_RESULT_1` through `ABM3_DC_ABM1_HG_RESULT_24`, all represented as full 32-bit result words.
- `ABM3_DC_ABM1_BL_MASTER_LOCK`, a bit-31 backlight master-lock field.

The DPIA MU portion covers:

- `DPIA_MU_RBBMIF_TIMEOUT_CTRL`: 20-bit timeout delay and upper timeout hold fields.
- `DPIA_MU_RBBMIF_TIMEOUT_CTRL2`: timeout disable bit.
- `DPIA_MU_RBBMIF_STATUS`: invalid-access flag/type/address, timeout readback status, and invalid-access status clear.

The Azalia/HDA controller and endpoint portion covers:

- CORB fields for write/read pointers, read-pointer reset, DMA engine enable, memory-error interrupt enable/status, and CORB size/capability.
- RIRB fields for lower/upper base addresses, write-pointer reset, response interrupt count, DMA enable, response interrupt/overrun controls, status bits, and RIRB size/capability.
- Immediate command output/input/status fields for codec address, verb/payload, data/index aliases, response readback, busy, and result-valid bits.
- DMA position buffer lower/upper base address fields, including enable and unimplemented low bits.
- Endpoint aliases for output and input immediate command data/index registers.

Full-register fields use masks such as `0xFFFFFFFFL`. Narrow fields use masks consistent with their shift and width, such as `0x00FFFFFFL` for 24-bit counters, `0x000003FFL`/`0x03FF0000L` for 10-bit luma values, and `0x80000000L` for bit-31 lock/reset/clear flags.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated header order:

1. Finish the visible ABM3 ABM1 register-field definitions.
2. Switch address-block comments to `dce_dpia_dpia_mu0_dpiadec` and define DPIA MU timeout/status field constants.
3. Switch to `dce_dc_hda_azcontroller_azdec` and define HDA CORB/RIRB/immediate-command/DMA-position field constants.
4. Define minimal endpoint and input-endpoint immediate-command aliases.
5. Close the header guard with `#endif`.

External driver code supplies the actual control flow by including this header, reading or writing the matching MMIO registers, and applying these masks/shifts through AMD register helper macros.

## State And Data Effects

This chunk has no storage and mutates no software state directly. It describes hardware state that other DCN 3.1.4 code may read or write:

- ABM3 ABM1 ACE/HGLS state for adaptive brightness/backlight control, histogram and luma statistic collection, double-buffer update status, missed-frame reporting, and register locking.
- DPIA MU RBBMIF state for invalid register accesses and timeout handling.
- HDA Azalia controller state for command/output rings, response/input rings, immediate codec commands, immediate responses, and DMA position buffer configuration.

Correctness of these constants affects every consumer that composes register writes or decodes register readbacks for these blocks. The constants themselves are compile-time substitutions only.

## Dependencies

This chunk depends on generated companion register-address headers and AMD display register-access infrastructure:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h` provides matching `reg...` address and `..._BASE_IDX` constants for the registers named here.
- DCN 3.1.4 display code includes this header together with the offset header, including `display/dmub/src/dmub_dcn314.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dc/resource/dcn314/dcn314_resource.c`.
- Register helper macros outside this file combine the address constants with these `_SHIFT` and `_MASK` definitions.
- The field layouts depend on the DCN 3.1.4 hardware register specification for ABM3, DPIA MU, and HDA/Azalia blocks.

There are no local includes, conditionals, or macro expansions visible in this slice beyond simple object-like `#define` directives.

## Risks And Invariants

- The chunk starts mid-register: the `ABM3_DC_ABM1_ACE_THRES_34` shift definitions and earlier masks are outside this range. A reader needs the previous chunk for the complete field list.
- The chunk ends at the file guard close. Any missing or malformed `#endif` would affect the entire generated header, but the visible closing directive is present.
- Shift/mask pairs must remain numerically consistent. For example, bit-31 fields use shift `0x1f` and mask `0x80000000L`, while the 24-bit LS counters use `0x00FFFFFFL`.
- Several HDA logical registers share the same address in the offset header but expose different byte/bit views here, such as CORB control/status/size and RIRB control/status/size. Consumers must use the correct field names for the intended register view.
- Repeated full-width fields, especially `ABM3_DC_ABM1_HG_RESULT_1` through `_24`, are easy to mistype. Such mistakes would compile because these are only macros, but they would decode or program the wrong hardware field.
- `0xFFFFFFFFL` and `0x80000000L` are signed `long` literals on some C ABIs. Consumers should treat them as register bit patterns in unsigned integer contexts.
- Clear/status bits such as missed-frame clear and invalid-access status clear likely have hardware side effects when written. This header does not express write-one-to-clear or ordering requirements; those must be handled by callers and hardware docs.

## Unresolved Cross-Chunk References

- The beginning of `ABM3_DC_ABM1_ACE_THRES_34` is before line 61510, so the full threshold register field contract is not visible here.
- Earlier ABM3 ABM1 ACE threshold, slope, and control fields are outside this chunk and are needed to understand the full ACE programming sequence.
- The companion offset definitions are outside this chunk; they are required to map these masks/shifts to concrete register addresses and base indices.
- Runtime users of these symbols are outside this header slice, so locking protocols, polling loops, register write ordering, and side-effect handling cannot be confirmed here.
- Similar definitions in other DCN generation headers suggest repeated hardware schemas, but cross-version compatibility is not established by this chunk alone.
