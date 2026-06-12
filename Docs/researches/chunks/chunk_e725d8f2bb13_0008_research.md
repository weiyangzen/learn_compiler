# Chunk Research: chunk_e725d8f2bb13_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 16399-18719

## Scope

This chunk is a generated AMD MMHUB 1.8.0 register shift/mask header slice. It contains preprocessor field metadata only: 2,191 `#define` lines, with 1,090 `__SHIFT` constants and 1,101 `_MASK` constants. There are no C functions, structs, enums, declarations, or executable statements in this range.

The range starts in the middle of `MMEA3_LATENCY_SAMPLING`: the `__SHIFT` definitions for that register are above the chunk, while this chunk begins with the masks. It then covers the tail of the MMEA3 register-field block and a large portion of the `aid_mmhub_ea_mmeadec4` / MMEA4 block. The range ends in the middle of `MMEA4_MISC2`, after the `BLOCK_REQUESTS` mask and before the remaining throttle/status masks.

## APIs And Data Defined

- The public surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values provide the least-significant bit position for a field; `_MASK` values provide the already-positioned 32-bit field mask.
- These macros are field-layout metadata, not MMIO addresses. They depend on matching register offset macros from `mmhub_1_8_0_offset.h`, such as `regMMEA3_*` and `regMMEA4_*`.
- The MMEA3 portion covers latency-sampling masks, perf counters, uncorrectable and correctable error status registers, DSM/error-injection controls, clock-gating/test controls, EDC mode, error status, miscellaneous arbitration throttles, and always-on link-manager fields.
- The MMEA4 portion begins at `// addressBlock: aid_mmhub_ea_mmeadec4` and covers DRAM, GMI, and IO arbitration/client mapping registers; priority age, fixed priority, urgency, urgency masking, and quantization registers; SDP arbitration/priority/credit/reserve/request controls; miscellaneous routing and latency-sampling controls; perf counters; uncorrectable error status; DSM controls; clock-gating/test controls; EDC mode; error status; and the start of `MMEA4_MISC2`.
- Repeated register families use a consistent field pattern across read/write and DRAM/GMI/IO variants: `CLI2GRP_MAP*`, `GRP2VC_MAP`, `*_LAZY`, `*_CAM_CNTL`, page/group burst, priority age/queue/fixed/urgency, urgency masking, and priority quantization.

## Control Flow

There is no runtime control flow in this header chunk. The constants influence runtime behavior only after inclusion by driver code:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes `mmhub_1_8_0_offset.h` and this `mmhub_1_8_0_sh_mask.h` header.
2. Register helper macros such as `SOC15_REG_FIELD(...)`, `AMDGPU_RAS_REG_ENTRY(...)`, and MMIO read/write helpers combine register offsets with matching shift/mask metadata.
3. Runtime paths in the MMHUB driver program or inspect hardware fields for VM setup, arbitration behavior, error status, RAS handling, clock gating, and diagnostic/performance controls.
4. This chunk's constants do not branch, call code, or allocate state; they only determine which hardware bits are read, modified, cleared, or reported by consumers.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- Consumers use these constants to mutate or inspect MMEA3/MMEA4 hardware state inside MMHUB.
- DRAM/GMI/IO arbitration fields define client-to-group mappings, group-to-VC mappings, laziness thresholds, CAM behavior, burst limits, priority age/queue/fixed/urgency settings, urgency masking per client/group, and priority quantum values.
- SDP fields define arbitration weights/final selection, per-target priority, credit counts, tag/VCC/VCD reserves, command limits, and request throttling or blocking behavior.
- Error-related fields expose UE/CE status validity, address validity, memory IDs, ECC/parity flags, error info, UE/FED counters, SDP response statuses, fatal/error interrupt controls, busy-on-error behavior, FUE flags, and clear/status bits.
- DSM and DSM2 fields configure memory error irritator data, single-write behavior, error injection enables, injection delay selection, and a shared injection delay field for DRAM, GMI, IO, return-tag, and MAM memories.
- Clock/test fields under `CGTT_CLK_CTRL`, `EDC_MODE`, `ERR_STATUS`, `MISC`, `MISC2`, `MISC_AON`, latency sampling, and perf-counter registers control or report clock gating, EDC behavior, sampler selection, perf-counter selection/modes/triggers, request blocking, throttles, and link-manager hysteresis.

## Dependencies

- Direct source dependency: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this file and the matching `mmhub_1_8_0_offset.h`.
- Address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h` supplies `regMMEA3_*` and `regMMEA4_*` offsets and base indices for the register names in this chunk.
- RAS paths in `mmhub_v1_8.c` reference MMEA3 and MMEA4 UE/CE status register pairs; this chunk contains MMEA3 UE/CE field definitions and MMEA4 UE field definitions, while MMEA4 CE field definitions continue after this chunk.
- Runtime register access depends on AMDGPU/SOC15 helpers that expect the generated naming convention to match exactly between register offsets, shifts, and masks.
- Semantic dependencies not present in the chunk include the ASIC register database/specification, legal field encodings, reset values, write-one-clear behavior, and side effects of error injection or request blocking fields.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently read or update the wrong hardware bit while still compiling.
- Shift/mask pairs must remain aligned by register and field name. This chunk has boundary splits: `MMEA3_LATENCY_SAMPLING` shifts are in the previous chunk, and several `MMEA4_MISC2` masks are in the next chunk.
- The repeated MMEA3/MMEA4 and DRAM/GMI/IO register shapes are vulnerable to generation or copy drift; names may look correct while pointing at the wrong bit positions.
- Status and clear/control bits share registers in several places, especially error status, DSM injection, SDP request control, and `MISC2` request blocking. Consumers must preserve unrelated fields and respect any write-one-clear semantics.
- Error injection and DSM controls are high-risk hardware test knobs. Incorrect masks could inject errors into the wrong memory path or fail to gate injection timing correctly.
- Arbitration and priority fields affect memory-hub scheduling behavior. Incorrect masks can cause performance regressions, starvation, wrong virtual-channel mapping, or blocked/throttled traffic.
- Wide masks such as full 32-bit counters and dense urgency-masking fields are expected in generated register headers and should not be treated as suspicious solely because they cover many bits.

## Unresolved Cross-Chunk References

- Lines before 16399 contain the `MMEA3_LATENCY_SAMPLING` comment and all its `__SHIFT` definitions, plus earlier `MMEA3_MISC` fields.
- Lines after 18719 contain the remaining `MMEA4_MISC2` masks for `REQUESTS_BLOCKED`, DRAM/GMI read/write throttles, and then `MMEA4_CE_ERR_STATUS_*`, `MMEA4_MISC_AON`, and later MMEA4 fields.
- This chunk cannot prove that every visible field has a matching offset macro; full validation requires cross-checking `mmhub_1_8_0_offset.h`.
- The exact meaning of field encodings, reset values, side effects, and legal programming sequences requires AMD ASIC documentation or the generator inputs outside this chunk.
- Consumers outside `mmhub_v1_8.c` may reach these macros through broader generated-header inclusion patterns or shared SOC15 helper macros; this chunk alone does not identify every transitive use.
