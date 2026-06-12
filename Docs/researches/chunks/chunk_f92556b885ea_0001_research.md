# Chunk Research: chunk_f92556b885ea_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_sh_mask.h`
Line range: 1-5144

## Scope

This chunk is the opening slice of the generated GMC 7.0 register shift/mask header. It contains the AMD MIT-style license, opens the `GMC_7_0_SH_MASK_H` include guard, and defines preprocessor constants for bitfield masks and shifts within GMC 7.0 registers.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible register-field groups cover memory-controller configuration and arbitration, ECC/fatal-error handling, DRAM timing, CITF and hub credit/weight controls, read/write request and data-path clients, RPB, VM aperture and TLB controls, XPB peer/P2P routing, XBAR credits/performance monitors, many GMC performance counters, ATC/ATS/L1/L2/PASID fields, and the start of GMCON register-engine/stutter-control fields.

The chunk ends in the middle of `GMCON_MISC`: `GMCON_MISC__STCTRL_DISABLE_GMC_OFFLINE_*` is visible at lines 5143-5144, while later `GMCON_MISC` fields and `GMCON_MISC2` begin immediately after the requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` constants encode the raw bit mask for a field in a 32-bit register value, for example `MC_CONFIG__MCDW_WR_ENABLE_MASK 0x1`, `MC_ARB_GECC2_STATUS__UNCORR_STS0_MASK 0x2`, and `ATC_VMID15_PASID_MAPPING__VALID_MASK 0x80000000`.
- `__SHIFT` constants encode the least-significant-bit position for the same field, for example `MC_CONFIG__MCDW_WR_ENABLE__SHIFT 0x0`, `MC_ARB_GECC2_STATUS__UNCORR_STS0__SHIFT 0x1`, and `ATC_VMID15_PASID_MAPPING__VALID__SHIFT 0x1f`.
- Lines 1-5144 contain 5,119 `#define` directives: one include-guard macro, 2,559 visible `_MASK` macros, and 2,559 visible `__SHIFT` macros. The requested range has complete mask/shift pairing for every visible field in the range.
- Address/register-number constants are not defined here. They are supplied by the companion `gmc_7_0_d.h` header with `mm<REGISTER>` names such as `mmMC_CONFIG` and `mmMC_ARB_RAMCFG`.

Major visible register families include:

- MC configuration and arbitration: `MC_CONFIG`, `MC_CONFIG_MCD`, `MC_CG_CONFIG`, `MC_ARB_*`, DRAM timing, refresh, power-management, bank/rank/row configuration, write/read throttling, latency tracking, and busy-status fields.
- ECC and fatal-error controls: `MC_ARB_FED_CNTL`, `MC_ARB_GECC2_STATUS`, `MC_ARB_GECC2_MISC`, `MC_ARB_GECC2_DEBUG`, `MC_ARB_GECC2_DEBUG2`, `MC_ARB_GECC2`, and `MC_ARB_GECC2_CLI`.
- CITF and hub request/return paths: `MC_CITF_*`, `MC_HUB_MISC_*`, `MC_HUB_RDREQ_*`, `MC_HUB_WDP_*`, `MC_HUB_WRRET_*`, client-specific credit/weight/priority fields for MCDW/MCDX/MCDY/MCDZ, CP, SDMA, HDP, UVD, VCE, SMU, RLC, MCIF, XDMAM, SAM, CPC/CPF, and related units.
- Read/write grouping and RPB: `MC_RD_*`, `MC_WR_*`, `MC_RPB_*`, group weights, CID queue controls, interface controls, arbitration, switch/combine controls, and RPB performance counter fields.
- VM and TLB controls: `MC_VM_FB_LOCATION`, `MC_VM_AGP_*`, system aperture fields, DC write hit regions, `MC_VM_MX_L1_TLB_CNTL`, `MC_VM_MB_*`, `MC_VM_MD_*`, L1 TLB debug/status fields, and L2 arbiter credit fields.
- XPB and XBAR routing: `MC_XPB_*` source apertures, destination maps, CLG config blocks, P2P BARs, peer system BARs, XDMA routing, sticky status, pipe/sub-control fields, and `MC_XBAR_*` address decode, credits, channel remap, arbitration, and perf monitor fields.
- Performance monitors: repeated `*_PERFCOUNTER_LO`, `*_PERFCOUNTER_HI`, `*_PERFCOUNTERn_CFG`, and `*_PERFCOUNTER_RSLT_CNTL` groups for CITF, HUB, RPB, MCBVM, MCDVM, VM L2, ARB, ATC, and CHUB ATC.
- ATC and ATS: VM aperture controls, ATS control/debug/fault/status/default-page fields, ATC clock-gating fields, L2/L1 TLB controls and debug/status fields, PASID mapping update status, and per-VMID PASID mapping fields for VMID0 through VMID15.
- GMCON start: register-engine RAM index/data and execute fields, plus the first visible `GMCON_MISC` register-engine and stutter-control fields.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor expansion by driver code that reads, writes, or updates MMIO register fields.

The typical consuming flow is:

1. A GMC/GFX7 consumer includes `gmc_7_0_d.h` for `mm<REGISTER>` address constants and `gmc_7_0_sh_mask.h` for `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
2. Code reads or constructs a 32-bit register value with helpers such as `RREG32`, `WREG32`, `REG_GET_FIELD`, or `REG_SET_FIELD`.
3. Field update helpers paste the register and field names into the mask/shift macros from this header.
4. The final value is written back to hardware or decoded into driver state.

This chunk therefore affects control flow indirectly. Incorrect masks or shifts can make later branches and hardware programming decisions operate on the wrong bits while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to encode and decode GMC hardware register state.
- Hardware state reached through consumers includes memory-controller arbitration, DRAM timing, return credits, hub request routing, VM apertures and TLBs, ATC/ATS translation state, PASID validity, performance-monitor selection, crossbar/XPB routing, ECC handling, and GMC stutter/register-engine behavior.
- Driver software state can also be derived from these fields. For example, `gfx_v7_0.c` reads `mmMC_ARB_RAMCFG` and decodes fields such as `MC_ARB_RAMCFG__NOOFBANK` and `MC_ARB_RAMCFG__NOOFRANKS` into `adev->gfx.config`.
- The naming convention is part of the API. Generic AMD register helpers depend on exact `REGISTER, FIELD` token names to expand to `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v7_0.c` directly includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_0_d.h`.
- `gmc_7_0_d.h` supplies the companion register address macros. This chunk only supplies field layout, not register addresses.
- AMD GPU register helper macros such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the `REGISTER__FIELD_MASK`/`REGISTER__FIELD__SHIFT` naming contract.
- Low-level MMIO helpers such as `RREG32` and `WREG32` provide the runtime register access that uses these constants after address constants from `_d.h` are selected.
- Neighbor generated headers such as `gmc_7_1_sh_mask.h`, `gmc_8_1_sh_mask.h`, and `gmc_8_2_sh_mask.h` expose related ASIC-generation field contracts, but this header is the specific GMC 7.0 bitfield contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift silently changes hardware bit interpretation and can corrupt register programming while preserving compilation.
- Every visible field in this range has a `_MASK` and matching `__SHIFT`; validators should preserve this pairing.
- Some masks intentionally cover reserved or debug fields, such as `RSVD*` and `DEBUG_RSV`. These should not be removed just because normal driver code may not use them.
- Repeated register families are intentionally regular. Examples include VMID0-15 PASID mappings, per-client hub request/data-path controls, performance counter blocks, XPB CLG configs, P2P BARs, and router destination maps. Copy/paste or generation drift in one instance can target the wrong VMID, client, route, or counter while looking locally plausible.
- Field width must be inferred from masks, not from shift names. For example, `ATC_VMIDn_PASID_MAPPING__PASID_MASK` is a 16-bit field at shift 0, while `VALID` is a single high bit at shift 31.
- The include guard opens in this chunk and closes at the end of the full file, outside the requested range. Lines 1-5144 are not a standalone complete header.
- Manual edits are high risk because the file is generated hardware documentation. Regeneration from the authoritative register database is safer than hand-editing except for documented downstream fixes.

## Unresolved Cross-Chunk References

- The remainder of `gmc_7_0_sh_mask.h` after line 5144 contains the rest of `GMCON_MISC`, `GMCON_MISC2`, further GMCON stutter-control save-range fields, additional register masks/shifts, and the closing `#endif`.
- Absolute MMIO addresses require `gmc_7_0_d.h`; this chunk cannot resolve register offsets by itself.
- Runtime behavior is implemented outside this header, primarily in GFX/GMC/VM initialization, memory-configuration, performance-counter, and power-management paths that consume these macros.
- Field meanings beyond their symbolic names require the external hardware register database or generated documentation source; this chunk only preserves names, masks, and shifts.
- Cross-generation compatibility with `gmc_7_1_sh_mask.h` or later GMC headers cannot be inferred solely from this chunk, even when field names and values appear similar.
