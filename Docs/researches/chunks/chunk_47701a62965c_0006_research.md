# Chunk Research: chunk_47701a62965c_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 11829-14192

## Scope

This chunk is a generated-style AMD MMHUB 9.4.1 shift/mask header section for `MMEA1_*` registers. It contains only preprocessor constants: field `__SHIFT` values and matching `_MASK` values for 32-bit MMIO register bitfields. There are no C functions, structs, inline helpers, data objects, or runtime branches in this range.

The requested line range contains 2,364 physical lines, including 2,170 `#define` lines and 194 register comment headers. It starts in the middle of `MMEA1_DRAM_WR_PRI_QUANT_PRI2` and ends at the final mask for `MMEA1_PERFCOUNTER1_CFG`.

## APIs And Exposed Constants

The API surface is macro-only. Downstream code can compose and extract register fields by combining constants named:

- `MMEA1_<REGISTER>__<FIELD>__SHIFT`
- `MMEA1_<REGISTER>__<FIELD>_MASK`

Major groups in this chunk:

- DRAM write priority quantum tail: completes `MMEA1_DRAM_WR_PRI_QUANT_PRI2` and defines `MMEA1_DRAM_WR_PRI_QUANT_PRI3`, with four 8-bit `GROUP*_THRESHOLD` fields.
- GMI read/write client mapping and arbitration: `MMEA1_GMI_RD_CLI2GRP_MAP[0-1]`, `MMEA1_GMI_WR_CLI2GRP_MAP[0-1]`, group-to-VC maps, lazy request accumulation controls, CAM controls, page burst, priority aging, queuing, fixed priority, urgency, urgency masking, and priority quantum registers.
- Address normalization: `MMEA1_ADDRNORM_BASE_ADDR[0-5]`, `LIMIT_ADDR[0-5]`, odd-range `OFFSET_ADDR[1,3,5]`, DRAM/GMI hole controls, non-power-of-two channel config, and global controls. These describe address-range validity, legacy MMIO holes, interleave dimensions, destination fabric IDs, high-address offsets, and channel-space sizing.
- Address decode and hashing: `MMEA1_ADDRDEC_BANK_CFG`, `MMEA1_ADDRDEC_MISC_CFG`, DRAM/GMI address hash registers for banks, pseudo-channel, chip-select, and harvest enable, plus repeated `MMEA1_ADDRDEC[0-2]_*` decode blocks for base addresses, address masks/config/selectors, column selectors, and row-mapping selectors for primary and secondary chip-select pairs.
- IO read/write arbitration: `MMEA1_IO_RD_CLI2GRP_MAP[0-1]`, `MMEA1_IO_WR_CLI2GRP_MAP[0-1]`, combine flush controls, group burst, priority age/queuing/fixed/urgency/masking, and priority quantum registers.
- SDP arbitration and credits: `MMEA1_SDP_ARB_DRAM`, `MMEA1_SDP_ARB_GMI`, `MMEA1_SDP_ARB_FINAL`, DRAM/GMI/IO group priorities, SDP tag/response credits, tag reserve, VCC/VCD reserve, and request controls.
- Miscellaneous behavior and observability: `MMEA1_MISC`, `MMEA1_LATENCY_SAMPLING`, `MMEA1_PERFCOUNTER_LO`, `MMEA1_PERFCOUNTER_HI`, `MMEA1_PERFCOUNTER0_CFG`, and `MMEA1_PERFCOUNTER1_CFG`.

Repeated field layout patterns are important API contracts. Client-to-group maps pack 16 2-bit `CID*_GROUP` fields per register. Group-to-VC maps pack four 3-bit VC selectors. Priority and quantum registers commonly pack four 8-bit group fields or eight 4-bit read/write group priorities. Address decode selectors pack multiple 4-bit or 5-bit address-bit selectors into a single 32-bit register.

## Control Flow

There is no executable control flow in this chunk. The implied control flow occurs in consumers:

1. Include `mmhub_9_4_1_sh_mask.h` with the corresponding offset and default headers.
2. Read or construct a 32-bit register value.
3. Use these masks and shifts to set, clear, or extract fields.
4. Write values to MMHUB registers through AMDGPU/SOC15 register access helpers.

The constants therefore influence hardware programming paths indirectly. A wrong mask or shift can alter MMHUB arbitration, address decoding, or performance-counter behavior even though this header itself has no runtime statements.

## State Modeled

The modeled state is MMHUB `MMEA1` hardware register state. The chunk describes bit-level state for:

- Traffic classification: read/write clients mapped to groups for GMI and IO.
- Arbitration behavior: age thresholds, urgency, fixed priority, quantum thresholds, burst limits, early switching, chain breaking, and read/write switching policy.
- Virtual-channel assignment and resource reservation: group-to-VC maps, SDP tag limits, reserved tags, VCC/VCD credits, and early write-return enable bits.
- Address translation/normalization: active ranges, base/limit addresses, interleave count, socket/die/channel selection, MMIO/DRAM holes, non-power-of-two channel sizing, global address normalization enable/offset fields.
- Address decode: bank masks, bank group settings, pseudo-channel/channel/chip-select masks, hash source bits, harvest masks, base addresses per chip select, address masks, row/column/bank selectors, row-map selectors, and row-MSB inversion fields.
- Observability: latency sampling filters and two MMHUB performance counter configuration/register-value fields.

All state represented here is external hardware state; the C preprocessor macros do not allocate or mutate software state.

## Dependencies

This header depends on the include guard declared earlier in the file and is paired with:

- `mmhub_9_4_1_offset.h`, which supplies register addresses such as `mmMMEA1_*`.
- `mmhub_9_4_1_default.h`, which supplies reset/default values for the same register family.
- AMDGPU MMHUB implementation code, notably `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes this header with the offset/default headers.

The macros also depend on naming consistency with generated register specs. The `MMEA1_*` prefix distinguishes these fields from adjacent MMHUB address blocks in the same header and from other ASIC generations.

## Risks

- Boundary risk: line 11829 starts after the first two `MMEA1_DRAM_WR_PRI_QUANT_PRI2` shift macros and after its comment header. A per-file merge must combine this with the previous chunk to reconstruct the full register definition.
- Hardware programming risk: masks and shifts are unchecked constants. Any transcription or generation error can silently program the wrong bits and affect memory routing, address decode, arbitration fairness, or hardware performance counter setup.
- Repetition risk: many register families repeat nearly identical layouts across read/write, DRAM/GMI/IO, `ADDRDEC[0-2]`, chip-select pairs, and secondary chip-select pairs. Copy/paste or generator drift can be hard to spot during review.
- Width/sign risk: masks use `L`-suffixed constants including high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`. Consumers should use unsigned-width-aware operations where needed to avoid sign-extension surprises on platforms where `long` interpretation matters.
- Semantic risk: field names expose hardware concepts but not value enumerations. For example, interleave counts, VC selectors, priority modes, dynamic link manager modes, and performance modes require external register documentation or driver conventions to interpret valid values.

## Unresolved Cross-Chunk References

- Previous chunk: `MMEA1_DRAM_WR_PRI_QUANT_PRI2` begins at line 11826, while this chunk starts at line 11829. The missing local context includes the comment header plus `GROUP0_THRESHOLD__SHIFT` and `GROUP1_THRESHOLD__SHIFT`.
- Previous chunk: adjacent DRAM read/write priority and urgency definitions before `MMEA1_DRAM_WR_PRI_QUANT_PRI2` are needed to compare DRAM arbitration layout symmetry with the GMI and IO groups covered here.
- Next chunk: line 14193 starts `MMEA1_PERFCOUNTER_RSLT_CNTL`; this chunk stops at `MMEA1_PERFCOUNTER1_CFG__CLEAR_MASK`. Performance-counter result control semantics are therefore incomplete here.
- Whole-file context: the file begins with other address blocks and ends with VML2 performance counter definitions. Those surrounding chunks are needed to determine whether `MMEA1` field layouts are mirrored elsewhere or used as a generated schema pattern.
