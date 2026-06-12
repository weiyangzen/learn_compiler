# Chunk Research: chunk_8097352c449c_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 18908-21251

## Scope

This chunk is a generated-style AMD MMHUB 9.4.1 register shift/mask header segment. It does not define functions, structs, executable statements, or local variables. Its public surface is preprocessor constants used by other AMDGPU MMHUB code to compose, update, and decode 32-bit register values.

The visible register families cover:

- Tail of `MMEA3_ADDRDEC0` column/row-map selection fields.
- Complete `MMEA3_ADDRDEC1` and `MMEA3_ADDRDEC2` address decoder field definitions.
- `MMEA3` address normalization, IO client grouping, IO priority, SDP arbitration, credits, request controls, latency sampling, performance counters, EDC/DSM/error-injection, clock-gating, error-status, and address-decoder selection fields.
- Beginning of address block `mmhub_ea_mmeadec4`, including `MMEA4_DRAM_*` and `MMEA4_GMI_*` grouping, lazy accumulation, CAM, burst, and priority fields through the start of `MMEA4_GMI_WR_PRI_URGENCY`.

## APIs And Macro Surface

Every exposed item follows the local register-field naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register.

These macros are intended to be paired with register-address definitions from companion generated headers and with AMDGPU register access helpers in C code. They are not self-contained APIs; without the corresponding register offsets and register write/read helpers, they only describe bit layout.

Important API families in this chunk:

- `MMEA3_ADDRDEC0_COL_SEL_HI_*` and `MMEA3_ADDRDEC0_RM_SEL_*` expose high-column selection and row-map/channel-bit selection for chip-select groups `CS01`, `CS23`, `SECCS01`, and `SECCS23`.
- `MMEA3_ADDRDEC1_*` and `MMEA3_ADDRDEC2_*` expose a repeated address decoder schema:
  - base-address registers for primary chip selects `CS0..CS3` and secondary chip selects `SECCS0..SECCS3`;
  - address masks for `CS01`, `CS23`, `SECCS01`, and `SECCS23`;
  - address geometry configuration fields such as `NUM_BANK_GROUPS`, `NUM_RM`, `NUM_ROW_LO`, `NUM_ROW_HI`, `NUM_COL`, `NUM_BANKS`, and `HI_COL_EN`;
  - bank, row, and column bit selection fields;
  - row-map selectors `RM0..RM2`, `CHAN_BIT`, and even/odd row-MSB inversion fields.
- `MMEA3_ADDRNORMDRAM_GLOBAL_CNTL` and `MMEA3_ADDRNORMGMI_GLOBAL_CNTL` expose global hash interleave enables for 64K, 2M, and 1G modes.
- `MMEA3_IO_*` exposes IO-side client-to-group maps, read/write combine flush timers, group burst limits, per-group aging, queuing, fixed-priority, urgency, urgency masking by client ID, and quantized priority thresholds.
- `MMEA3_SDP_*` exposes arbitration and credit state for DRAM, GMI, and IO paths, including final burst limits, read-only virtual channel flags, error event/halt request bits, virtual-channel priority, tag reserves, credit reserves, and request override controls.
- `MMEA3_MISC`, `MMEA3_MISC2`, and `MMEA3_ADDRDEC_SELECT` expose cross-path policy bits for relative priority, early write return, link manager thresholds, chip-select switching/favoring, IO read/write priority enablement, return swap mode, and channel ranges assigned to DRAM/GMI address decoders.
- `MMEA3_LATENCY_SAMPLING`, `MMEA3_PERFCOUNTER_*`, and `MMEA3_PERFCOUNTER_RSLT_CNTL` expose instrumentation controls and counter value fields.
- `MMEA3_EDC_*`, `MMEA3_DSM_*`, `MMEA3_CGTT_CLK_CTRL`, `MMEA3_EDC_MODE`, and `MMEA3_ERR_STATUS` expose error-detection counters, diagnostic/error-injection controls, clock gating overrides, EDC mode bits, and clear/status bits.
- `MMEA4_DRAM_*` and `MMEA4_GMI_*` in the `mmhub_ea_mmeadec4` address block expose the same class of group-mapping and arbitration knobs for DRAM and GMI paths: 32 client-ID group maps, group-to-VC maps, lazy accumulation thresholds/timeouts, CAM depth/reorder settings, page burst limits, and priority coefficients.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order, which mirrors hardware register grouping. C code that includes this header supplies the actual control flow by reading registers, clearing masked fields, shifting new values by `__SHIFT`, applying `_MASK`, and writing the final value back.

The implied hardware configuration flow visible from the field order is:

1. Address decoder programming maps MMHUB address bits into chip selects, banks, rows, columns, row-map selectors, and channel bits.
2. Address normalization global controls define hash interleave behavior for DRAM and GMI paths.
3. IO client IDs are assigned to arbitration groups, then read/write combining, burst, priority, urgency, and quantization behavior are tuned per group.
4. SDP arbitration selects how DRAM/GMI/IO request streams share final resources, virtual channels, tags, and credit pools.
5. Instrumentation and error-handling registers configure latency sampling, performance counters, EDC/DSM behavior, clock gating, error status clearing, and decoder selection.
6. The next address block starts analogous DRAM/GMI arbitration definitions for `MMEA4`.

Because this is a preprocessor-only header, there are no branches, loops, locking paths, error returns, or memory allocations to analyze in this chunk.

## State And Hardware Semantics

The chunk models persistent MMHUB hardware register state. The state is not stored in C objects here; it exists in hardware registers addressed elsewhere.

Address decoder state:

- `BASE_ADDR_*` fields combine a one-bit `CS_EN` enable with a broad `BASE_ADDR` field occupying bits 1-31.
- `ADDR_MASK_*` fields similarly occupy bits 1-31 and define address match coverage.
- `ADDR_CFG_*` encodes memory geometry and whether high column selection is enabled.
- `ADDR_SEL*`, `COL_SEL_*`, and `RM_SEL_*` fields encode how address bits are routed into bank, row, column, channel, and row-map decisions.
- `SECCS*` variants indicate a parallel secondary chip-select mapping path that must stay consistent with primary chip-select fields.

Arbitration and quality-of-service state:

- Client-to-group maps pack 16 client IDs per register using two-bit group selectors; `MAP0` covers CIDs 0-15 and `MAP1` covers CIDs 16-31.
- Group-to-VC maps use three-bit virtual-channel selectors for four groups.
- Lazy accumulation registers expose per-group delays plus request accumulation thresholds, timeouts, and idle maximums.
- CAM controls expose group depths, reorder limits, refill chaining, and page-based chaining.
- Priority registers expose aging rates, age coefficients, queuing coefficients, fixed coefficients, urgency coefficients, urgency modes, and quantization thresholds for read/write paths.
- Burst registers define low/high read and write limits in byte-wide fields.

Error, debug, and instrumentation state:

- EDC count registers expose small packed counters for SEC/DED/SED events across DRAM, GMI, IO, return tag memories, page memories, and MAM memories.
- DSM control registers expose diagnostic memory irritator data, single-write enables, error-injection enables, per-memory injection delay selection, and a global injection delay.
- `EDC_MODE` controls counted/propgated fatal/uncorrectable behavior and bypass.
- `ERR_STATUS` exposes read/write response status, data status/parity error, error-clear, busy-on-error, and FUE flag fields.
- Performance counter registers expose counter low/high values, compare value, per-counter event selection, modes, enable/clear bits, global result selection, trigger, clear-all, enable-any, and stop-on-saturate control.
- `CGTT_CLK_CTRL` exposes clock-gating delay, hysteresis, light-sleep override, soft stall overrides, and soft overrides for write/read/return/register paths.

## Dependencies

Visible dependencies are naming and layout dependencies rather than C includes:

- Consumers need companion register-address headers for the `MMEA3_*` and `MMEA4_*` register offsets. This `_sh_mask.h` chunk only defines bit positions and masks.
- Consumers need AMDGPU register access helpers and field-composition helpers or equivalent manual masking/shifting.
- The macros depend on a generated register database remaining internally consistent across address, shift, and mask headers. A mismatch between this file and offset/default-value headers would silently misprogram hardware.
- The same field layout appears repeated across read/write, DRAM/GMI/IO, and decoder instances, so callers likely rely on pattern symmetry when programming multiple paths.

## Risks And Edge Cases

- The chunk starts mid-register: lines 18908-18911 contain only remaining masks for `MMEA3_ADDRDEC0_COL_SEL_LO_CS23`; the corresponding comment and shifts are outside this chunk. A merged report must recover that context from the previous chunk.
- The chunk ends mid-register at `MMEA4_GMI_WR_PRI_URGENCY__GROUP0_URGENCY_MODE__SHIFT`; masks and remaining urgency-mode shifts for that register are expected after line 21251. A merged report must not treat the visible `MMEA4_GMI_WR_PRI_URGENCY` definition as complete.
- Many masks use high bits such as `0x80000000L` and `0xF0000000L`. This follows the generated style, but consumers should use unsigned-safe operations where required by local helpers to avoid signed-long surprises on architectures where `long` width/sign behavior matters.
- The packed fields are dense and adjacent. Any caller that writes a field without clearing by `_MASK` first can corrupt neighboring state.
- Address decoder fields must be programmed consistently across base address, mask, geometry, row/column/bank selection, and chip-select groups. The header cannot enforce that consistency.
- Primary and secondary chip-select variants have nearly identical field layouts. Copy/paste mistakes in consumers could program `CS*` when `SECCS*` was intended, or `CS01` when `CS23` was intended.
- EDC/DSM/error-injection controls are potentially destructive if enabled in production paths. The masks make the controls accessible but do not encode safety policy.
- `ERR_STATUS__CLEAR_ERROR_STATUS_MASK` is a control bit in a status register; read-modify-write code must account for write-one-to-clear or similar hardware semantics from external documentation/source code, because this header cannot express side effects.
- Repeated register families make generated-header drift hard to spot by review. Validation should prefer generated database checks or build-time register tests where available.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of `MMEA3_ADDRDEC0_COL_SEL_LO_CS23` and likely the earlier `MMEA3_ADDRDEC0` base, mask, address configuration, and low-column shift definitions.
- Next chunk context is needed to finish `MMEA4_GMI_WR_PRI_URGENCY` and continue the `mmhub_ea_mmeadec4` address block.
- The register offset definitions for all visible registers are outside this chunk, likely in a companion `*_offset.h` header.
- Any reset/default values, programming sequences, hardware errata, or caller-side validation are outside this chunk.
- The macro consumers that determine actual runtime control flow are outside this chunk, likely in AMDGPU MMHUB initialization, memory-controller configuration, performance-counter, and error-handling code.
