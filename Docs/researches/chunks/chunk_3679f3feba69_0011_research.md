# Chunk Research: chunk_3679f3feba69_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 23555-25911

## Scope

This chunk is a generated-style MMHUB 1.7 shift/mask header slice. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, structs, enums, conditionals, or executable statements.

The range starts in the middle of `MMEA4_ADDRNORM_MEGABASE_ADDR1`, after that register's earlier shift fields, and then covers the tail of the `mmhub_ea_mmeadec4` block: address normalization, address decode channels 0-2, IO arbitration/priority, SDP arbitration, performance/RAS/DSM/clock/error/misc fields, and `MMEA4_MISC_AON`. At line 25479 it switches to `addressBlock: mmhub_ea_mmeadec5`, covering `MMEA5` DRAM client/group mapping and DRAM priority controls, then ends mid-register in `MMEA5_GMI_RD_CLI2GRP_MAP1`.

Within the requested range there are 2,175 visible `#define` lines and 180 visible comment lines. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask.
- Register comments of the form `//MMEA...` group the following shift/mask symbols by hardware register.
- The `L` suffix on masks makes the constants long integer literals, matching the rest of AMD's generated register headers.

## APIs And Data Defined

The public surface is a set of preprocessor symbols for MMHUB MMEA4/MMEA5 register bitfield extraction and composition. These symbols are intended to be used with matching `mmhub_1_7_offset.h` register offset macros and helpers such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or related AMDGPU register access macros.

Major visible `MMEA4` register families include:

- Address normalization and routing fields: `ADDRNORM_MEGALIMIT_ADDR1`, DRAM/GMI hole controls, non-power-of-two channel config, DRAM/GMI global hash controls, megacontrol registers, and DRAM/GMI masking.
- Address decode fields for `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2`: base address enables for primary and secondary chip-selects, address masks, address config, bank/row/column selectors, row-mask selectors, channel-bit selection, and row-MSB inversion.
- IO client arbitration fields: read/write client-to-group maps for CIDs 0-31, combine flush, group burst, age/queuing/fixed/urgency coefficients, urgency mode/masking, and quantized priority thresholds.
- SDP arbitration and credit fields: DRAM/GMI/final arbitration burst limits, readonly VC flags, error/halt request controls, priority maps, credits, tag/VCC/VCD reserves, and request control.
- RAS and test-related fields: `PERFCOUNTER_*`, `EDC_CNT`, `EDC_CNT2`, `EDC_CNT3`, `EDC_MODE`, DSM single-write/error-injection controls, `ERR_STATUS`, and `LATENCY_SAMPLING`.
- Clock and misc controls: `CGTT_CLK_CTRL`, `MISC`, `MISC2`, `ADDRDEC_SELECT`, and always-on link-manager partial-ack controls in `MISC_AON`.

Visible `MMEA5` families begin at the `mmhub_ea_mmeadec5` address block and include:

- DRAM read/write client-to-group maps for CIDs 0-31.
- DRAM group-to-VC maps, lazy timer controls, CAM controls, page burst controls, and DRAM read/write priority age, queuing, fixed, urgency, and quantized-priority threshold registers.
- The beginning of GMI read client-to-group maps: all of `MMEA5_GMI_RD_CLI2GRP_MAP0` and the shift half of `MMEA5_GMI_RD_CLI2GRP_MAP1` for CIDs 16-28.

## Control Flow

There is no direct runtime control flow in this chunk. It affects control flow only through code that includes the header and expands these macros at compile time.

Typical consuming flow is:

1. MMHUB 1.7 driver code includes `mmhub_1_7_offset.h` and `mmhub_1_7_sh_mask.h`.
2. Register helper macros paste register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code reads a 32-bit MMIO register, extracts a field with `(value & mask) >> shift`, or constructs a new field value with shift/mask helpers.
4. The resulting value is used to configure hardware address decode/arbitration/RAS behavior or to report hardware status.

In this tree, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header. The visible direct use that maps strongly to this chunk is the RAS table around `MMEA4_EDC_CNT`, `MMEA4_EDC_CNT2`, `MMEA4_EDC_CNT3`, and corresponding MMEA5 EDC registers; the table uses `SOC15_REG_FIELD(...)` to fill masks and shifts, then `mmhub_v1_7_get_ras_error_count()` extracts SEC/DED counts from register values.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes packed hardware state that may be read or written elsewhere.

Hardware state represented by the `MMEA4` part includes:

- Physical address range validity, fabric destination ID, DRAM/GMI hole offsets, base/limit/megabase/megacontrol settings, channel interleave selectors, and address masking/hash controls.
- Address decoder state for DRAM/GMI channel ranges, chip-select enables, base/mask values, bank/bank-group/row/column mapping, row-mask mapping, and harvested bank controls.
- IO scheduling state for client ID grouping, VC mapping, burst size, priority aging, queuing, fixed priority, urgency modes, per-client urgency masks, and quantized priority thresholds.
- SDP scheduling state for DRAM/GMI/IO burst limits, readonly VCs, error/halt behavior, throttling, credits, reserve counts, and request-blocking behavior.
- RAS/diagnostic state for EDC counters, fatal/unrecoverable error propagation, error status/clear/busy/interrupt flags, DSM irritator data, single-write triggers, injected-error enables, and injection delays.
- Clock/power-control state for CGTT on/off timing, light-sleep override, soft stall/override controls, and always-on link manager partial-ack behavior.

Hardware state represented by the `MMEA5` part includes DRAM read/write client grouping, DRAM group-to-VC mapping, lazy behavior, CAM controls, page bursts, and DRAM read/write priority coefficients/thresholds. The GMI read mapping state begins at the end of the range but is incomplete.

Field names containing `STATUS`, `COUNT`, `BUSY`, `REQUESTS_BLOCKED`, `PERFCOUNTER`, `RSLT`, or `LATENCY` are likely status/counter paths by naming convention. Names containing `ENABLE`, `MASK`, `CLEAR`, `BYPASS`, `OVERRIDE`, `SELECT`, `THRESHOLD`, `PRIORITY`, `BURST`, `CREDITS`, or `INJECT` are likely control/configuration paths. This header does not encode access permissions, reset values, side effects, or write-one-to-clear rules.

## Dependencies

- `mmhub_1_7_offset.h` supplies the matching `regMMEA*` register offsets used with these field macros.
- `amdgpu/mmhub_v1_7.c` is the direct include user found in this tree. Its RAS paths depend on the EDC counter masks/shifts in this header to decode correctable and uncorrectable MMHUB error counts.
- AMDGPU/SOC15 helper macros outside this chunk, including `SOC15_REG_ENTRY`, `SOC15_REG_FIELD`, `REG_SET_FIELD`, `RREG32*`, and `WREG32*`, provide the actual register addressing and MMIO access.
- Neighboring chunks in this same oversized header define the missing beginning of `MMEA4_ADDRNORM_MEGABASE_ADDR1`, the rest of `MMEA5_GMI_RD_CLI2GRP_MAP1`, later MMEA5 GMI/IO/SDP/RAS fields, and the header guard/footer.
- The semantic source of truth is likely AMD's generated register database or hardware specification. This header exposes numeric bit layout but not policy-level programming sequences.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any shift or mask error can silently decode the wrong hardware field or write unrelated packed bits.
- The range contains many highly repetitive MMEA4 address decoder groups for channels 0-2 and chip-select pairs. Copy/paste mistakes between `CS01`, `CS23`, `SECCS01`, `SECCS23`, `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` are plausible and would still compile.
- Read/write and DRAM/GMI/IO register families are parallel but not interchangeable. Confusing `RD` with `WR`, `DRAM` with `GMI`, or `IO` with `SDP` would change scheduling or error reporting behavior.
- Error-counter fields are consumed by RAS code. A wrong `EDC_CNT*` mask/shift can over-report, under-report, or misclassify SEC/DED/FED/DED counters.
- DSM and error-injection controls are sensitive diagnostic paths. Setting an enable field or injection delay with stale data could intentionally create hardware errors.
- Error status fields mix status, clear, busy, ignore, and interrupt-control names in one register. Consumers need access-mode documentation before writing these fields.
- Some register comments have no following macros in this chunk, such as `MMEA4_DSM_CNTLB` and `MMEA4_DSM_CNTL2B`, so a parser must not assume every comment introduces visible fields.
- The line range starts and ends mid-register-definition, so local checks for complete shift/mask pairs will produce false positives unless adjacent chunks are considered.
- Generated token spelling is part of the API. Names such as `SED_COUNT`, `DED_COUNT`, `FUE_FLAG`, `FED`, `CSGROUP`, and `CLI2GRP` should not be normalized without checking all macro users.

## Unresolved Cross-Chunk References

- Lines before 23555 contain the comment and earlier fields for `MMEA4_ADDRNORM_MEGABASE_ADDR1`, including `ADDR_RNG_VAL`, `LGCY_MMIO_HOLE_EN`, interleave fields, and possibly the register comment. This chunk only starts at `BASE_ADDR__SHIFT` and masks.
- The earlier MMEA4 address normalization base/limit/offset ranges and previous MMEA instances are outside this chunk, so the full memory-range programming sequence cannot be reconstructed here.
- Lines after 25911 complete `MMEA5_GMI_RD_CLI2GRP_MAP1` with CIDs 29-31 and all mask fields, then likely continue into MMEA5 GMI write, IO, SDP, RAS, DSM, clock, and error-status definitions.
- Absolute register offsets, reset defaults, read/write permissions, write-clear behavior, and sequencing constraints require `mmhub_1_7_offset.h`, default headers if present, driver code, or hardware documentation.
- This chunk shows MMEA4 almost complete and MMEA5 just beginning. Cross-instance equivalence between MMEA4 and MMEA5 cannot be assumed from this slice alone.
