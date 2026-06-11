## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`

Partial AMDGPU MMHUB 1.7 register-offset header. This chunk is a generated-style C preprocessor map from symbolic register names to MMIO register offsets, plus paired `*_BASE_IDX` macros, all visible base indices set to `0`.

Purpose: provide compile-time register identifiers for AMD MMHUB blocks used by driver code that reads/writes ASIC registers through AMDGPU register-access helpers.

Important symbols/configuration:
- `regMMEA2_*` through `regMMEA5_*`: repeated MMEA address-decode blocks for `mmhub_ea_mmeadec2` to `mmhub_ea_mmeadec5`, with base-address comments `0x69600`, `0x69b00`, `0x6a000`, `0x6a500`.
- Each MMEA block defines DRAM/GMI/IO arbitration and priority registers, address normalization registers, address decoder chip-select registers, SDP arbitration/credits/reserve registers, performance counters, EDC/error/status, DSM, clock gating, and miscellaneous control registers.
- L1/L2 MMU/TLB blocks include:
  - `regMC_VM_MX_L1_TLB*_STATUS`
  - `regMC_VM_MX_L1_PERFCOUNTER*_CFG`, `*_LO`, `*_HI`
  - `regATC_L2_*`
  - `regL2TLB_*`
  - `regVM_L2_*`
  - `regVM_CONTEXT*_*`
- VM context programming symbols visible include context control, invalidate engine semaphore/request/ack registers, invalidate address ranges, and per-context page-table base/start/end low/high 32-bit register pairs.
- The chunk ends mid-definition at `regVM_CONTEXT13_PAGE_TABLE_END_ADDR_HI32_BASE_IDX`, so the source file continues beyond this excerpt.

Dependencies/integration:
- No functions, structs, includes, or runtime logic are visible in this chunk.
- These macros are intended to be consumed by AMDGPU/MMHUB implementation code and possibly paired with separate mask/shift headers for bitfield definitions.
- The register names encode hardware block topology and are ABI/binary-tooling relevant because changing numeric offsets would alter hardware programming behavior.

Risks:
- Manual edits are high risk: offsets are dense, repeated, and patterned; a single wrong hex value can target the wrong hardware register.
- The repeated MMEA2-5 layout has gaps and non-contiguous jumps, so consumers should not assume every logical register is sequential.
- The chunk is partial at both boundaries; do not infer the complete header guard, earlier blocks, later VM context definitions, or include relationships from this excerpt alone.
- Since all visible `*_BASE_IDX` values are `0`, any code relying on alternate base indices is not represented here.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Useful pattern: MMEA block offsets advance by `0x140` between instances here: MMEA2 starts at `0x0580`, MMEA3 at `0x06c0`, MMEA4 at `0x0800`, MMEA5 at `0x0940`.
- VM invalidate engines are enumerated visibly from `0` through `17`, with separate `SEM`, `REQ`, `ACK`, and address-range low/high registers.
- Page-table base/start/end registers are split into `LO32`/`HI32` pairs per VM context.
