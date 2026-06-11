## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 9.4.1 register field mask/shift header. It contains only C preprocessor constants: each register field has a `__SHIFT` bit offset and a matching `_MASK` value for packing/unpacking MMIO register fields.

Purpose:
- Defines bitfield layout for MMHUB/DAGB/MMEA registers used by AMDGPU low-level register programming.
- The visible chunk covers `DAGB4` read/write client arbitration, credits, clock gating, virtual-channel control, performance counters, FIFO status, and `MMEA0` DRAM/GMI client-group/virtual-channel/address-normalization fields.
- These macros are part of the hardware ABI: source code using them must match the ASIC register specification exactly.

Important symbols/configuration:
- `DAGB4_RD_*` and `DAGB4_WR_*`: read/write-side DAGB configuration, including GMI controls, DAGB enable bits, max burst, lazy timer, TLB credits, pool credits, VC controls, client controls, pending-status masks, and clock-gating override fields.
- `DAGB4_WRCLI0` through `DAGB4_WRCLI15`: repeated write-client control layouts with fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, bandwidth limits, and OSD limiter controls.
- `DAGB4_RD_VC0_CNTL` through `DAGB4_RD_VC7_CNTL`, plus matching `DAGB4_WR_VC*`: per-virtual-channel storage/EA credits, min/max bandwidth, and outstanding-request limiting.
- `DAGB4_PERFCOUNTER*_CFG`, `DAGB4_PERFCOUNTER_LO/HI`, `DAGB4_PERFCOUNTER_RSLT_CNTL`: performance counter selection, mode, enable, clear, triggers, and result fields.
- `MMEA0_DRAM_*` and `MMEA0_GMI_*`: client-ID to group maps, group-to-VC maps, lazy request accumulation controls, CAM depth/reorder controls, page-burst limits, and priority coefficients.
- `MMEA0_ADDRNORM_BASE_ADDR*`, `LIMIT_ADDR*`, `OFFSET_ADDR*`: address normalization range validity, legacy MMIO hole enable, interleave settings, base/limit address fields, destination fabric ID, and high-address offset fields.

Dependencies:
- No includes, functions, structs, or enums are visible in this chunk.
- The macros depend only on the C preprocessor and integer literal semantics.
- They are intended to be consumed by driver code that reads/writes MMIO registers, usually alongside a companion register-address header; that companion is not visible here.

Integration role:
- Provides symbolic names for hardware bit positions so AMDGPU code can build register values without hard-coded shifts/masks.
- Acts as a contract layer between driver source and ASIC register definitions.
- The repetitive naming pattern enables mechanical use by register access helpers and ASIC-specific initialization code.

Risks:
- A single incorrect mask or shift can silently program the wrong hardware field.
- Many repeated blocks differ only by prefix or index, so copy/generation errors are hard to spot manually.
- Several masks use high-bit constants such as `0x80000000L`; consumers should avoid signed-width assumptions and preserve the intended register-width behavior.
- The chunk begins and ends mid-token/mid-definition, so this partial view cannot confirm header guards, includes, complete file structure, or whether surrounding definitions are intact.

Study notes:
- Read these macros as register documentation, not executable logic.
- Most fields are compact packed bitfields: `CLIENT0..15`, `CID0..31`, `GROUP0..3`, and `VC0..7` patterns dominate.
- `DAGB4` appears focused on arbitration, credits, client/VC bandwidth, clock gating, and performance/status visibility.
- `MMEA0` appears focused on mapping request clients into groups/VCs, request accumulation/reordering policy, priority behavior, and address normalization ranges.
