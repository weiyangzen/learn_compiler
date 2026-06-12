# Chunk Research: chunk_bb4fd61654ef_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 46448-48790

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor constants only: visible API items are `#define` macros for bitfield shifts (`REGISTER__FIELD__SHIFT`) and masks (`REGISTER__FIELD_MASK`). There are no functions, structs, enums, include directives, executable statements, or mutable C data in this range.

The range starts at the tail of `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`, continues through the last visible `rcc_dwn_dev2` downstream-port fields, covers the complete `nbio_nbif0_rcc_dwnp_dev2_RCCPORTDEC` block, then covers almost all of the large `nbio_nbif0_bif_misc_bif_misc_regblk` block. It ends inside `nbio_nbif0_bif_rst_bif_rst_regblk`, after the first seven `BIF_GFX_DRV_VPU_RST` shift definitions but before that register's masks and later reset-control registers.

This chunk contributes 2,190 `#define` lines and 124 visible register-comment markers.

## APIs And Data Defined

- `RCC_DWN_DEV2_DN_PCIE_*` tail macros define downstream device 2 PCIe decode and strap fields, including hidden register decode enablement by generation, function 0 enable/multicast/MSI multi-capability strap bits, clock power-management strap, 64-bit master address strap, and master completion timeout strap.
- `RCC_DWNP_DEV2_*` macros define the downstream-port device 2 RCC port decoder fields for PCIe error reporting, AER header log timeout and timer expiry, immediate error-message sending, RX error ignore/timeout behavior, link-speed generation straps, link-bandwidth/state-change notification disable bits, multifunction strap, and LTR message information from the endpoint.
- `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, and `OUTSTANDING_VC_ALLOC` expose basic NBIF strap, scratch, interrupt-line, and outstanding virtual-channel allocation fields.
- `BIFC_MISC_CTRL0` and `BIFC_MISC_CTRL1` define broad BIF controller behavior switches and status/reporting controls for DMA, GSI, GMI, HST, SDP, atomic request handling, completion buffer behavior, PCIe capability protection, BME-drop policy, poison/error reporting, and request-attribute masking.
- `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG0`, and `BIFC_RCCBIH_BME_ERR_LOG1` provide per-device/function status and clear bits for DMA/RCCBIH activity while bus-master enable is low.
- `BIFC_DMA_ATTR_OVERRIDE_DEV*_F*_F*` and `BIFC_DMA_ATTR_CNTL2_DEV*` define repeated per-device/function controls for IDO, relaxed ordering, SNR, block-level behavior, and additional DMA attribute override selection across dev0 functions 0-7, dev1 functions 0-7, and dev2 functions 0-7.
- `BME_DUMMY_CNTL_0` and `BME_DUMMY_CNTL_1` define dummy response status controls for selected device/function combinations, including dev0/dev1 and dev2 ranges.
- `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_PASID_CHECK_DIS`, `BIFC_PASID_STS`, `BIFC_ATHUB_ACT_CNTL`, `BIFC_SDP_CNTL_0`, `BIFC_SDP_CNTL_1`, and `BIFC_SDP_CNTL_2` cover host arbitration, GSI/SMN request and response arbitration, PCIe function identity, PASID checks/status, ATHUB active transaction behavior, and SDP disconnect hysteresis/disconnect policy.
- `BIFC_PERF_CNTL_0`, `BIFC_PERF_CNTL_1`, and the four `BIFC_PERF_CNT_*` value registers define enable/reset/select fields and 32-bit readback masks for MMIO read/write and DMA read/write performance counters.
- `NBIF_REGIF_ERRSET_CTRL`, `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, and `NBIF_HST_MISC_CTRL` define register-interface error behavior and NBIF power-gating master/slave/misc/host controls.
- `SMN_MST_*` and `SMN_MST_EP_*` macros define SMN master behavior for upstream/downstream paths and per-endpoint/per-function policy: zero-byte-enable read/write enablement, posted-mask enablement, multi-transaction-ID disablement, and error-response data fill behavior.
- `BIF_SELFRING_*`, `NBIF_STRAP_WRITE_CTRL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `NBIF_PENDING_MISC_CNTL`, `BIF_GMI_WRR_WEIGHT*`, and `NBIF_PWRBRK_REQUEST` define interrupt/vector IDs, one-time strap-write enable, INTx/PMI D-state policy, FLR pending check disable controls, GMI weighted round-robin request weights, and power-break request bits.
- `BIF_ATOMIC_ERR_LOG_DEV*_F*`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `BIF_PASID_ERR_CLR` provide per-device/function atomic/PASID error status and clear fields.
- `OBFF_EMU_CFG`, `EP*_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK` define optimized-buffer-flush/fill emulation interrupt enablement, endpoint function urgent interrupt modes, and endpoint pending-block masks.
- `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, and `NBIF_SDP_VWR_*` define virtual-wire control, reset-delay, posted/block-level policy, per-set change disable/reset override/trigger fields, and write-trigger disable fields for SMN and SDP virtual-wire paths.
- `NBIF_MGCG_CTRL_LCLK` and `NBIF_DS_CTRL_LCLK` define LCLK medium-grain clock-gating and deep-sleep control fields, including enable, mode, hysteresis, and disable bits for HST/DMA/register/AER subdomains.
- `NBIF_SHUB_TODET_*` defines system hub timeout-detection enablement, AER logging, timer unit/count, client enable/status, and sync-flood control fields.
- `BIFC_*_POOLCRED_ALLOC`, `DISCON_HYSTERESIS_HEAD_CTRL`, `BIFC_PCIE_BDF_CNTL*`, and `BIFC_EARLY_WAKEUP_CNTL` define pooled credit allocation per virtual channel, disconnect hysteresis high bits, non-PCIe-function BDF class fields, and early wakeup controls.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, and the start of `BIF_GFX_DRV_VPU_RST` define reset enable/request bits for DSPT, endpoint config/private/sticky domains, SDP ports, SION always-on reset, strap reload/reset, SWUS shadow reset, core sticky/core reset, and driver-mode1 PF/VF reset controls. `BIF_GFX_DRV_VPU_RST` is incomplete at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The control-flow impact is indirect:

1. AMDGPU/NBIO code includes this header with the matching offset header.
2. Register access helpers combine a register address macro, a `__SHIFT` macro, and a `_MASK` macro to encode or decode 32-bit MMIO/SMN/PCIe register fields.
3. Callers perform read/modify/write, polling, status-clear, reset, or clock/power programming sequences based on the resulting constants.
4. Incorrect constants here would compile successfully in many cases but would steer later code to touch the wrong hardware bits.

Representative consumer surface visible outside the chunk includes `amdgpu/nbio_v7_0.c` and related NBIO files using `NBIF_MGCG_CTRL_LCLK__NBIF_MGCG_EN_LCLK_MASK` and `NBIF_MGCG_CTRL_LCLK__NBIF_MGCG_REG_DIS_LCLK_MASK` around `RREG32_PCIE`/`WREG32_PCIE` LCLK clock-gating updates.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its macros describe hardware state that consumers may read, write, set, clear, or poll. A single macro pair defines how software packs a specific field into a 32-bit register value.
- Visible state domains include PCIe downstream error handling and link capability straps, NBIF interrupt routing, DMA/host outstanding VC allocation, BIF controller ordering/arbitration/atomic/PASID policy, BME and PASID error latches, performance counter enable/reset/select/readback state, SMN/SDP virtual-wire trigger/reset behavior, LCLK clock-gating/deep-sleep controls, SHUB timeout detection, pooled credit allocations, BDF identity overrides, early wakeup enablement, and reset state for core/DSPT/endpoint/SDP domains.
- Several registers mix status bits with explicit clear bits in the same word, such as BME error logs, atomic error logs, DMA MP4 error logs, and PASID error clear registers. Generic field-update code must preserve access semantics that are not encoded in this header.
- Repeated device/function macros are separate API names even when layouts are structurally identical. Examples include `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `DEV2_F6_F7`, `BIF_ATOMIC_ERR_LOG_DEV0_F0` through `DEV2_F2`, and per-endpoint `SMN_MST_EP_CNTL*` bits.

## Dependencies

- The paired address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This chunk supplies bit positions and masks; the offset header supplies register offsets and base indices such as `regRCC_DWNP_DEV2_PCIE_ERR_CNTL`, `regBIFC_MISC_CTRL0`, `regNBIF_MGCG_CTRL_LCLK`, `regHARD_RST_CTRL`, and `regBIF_GFX_DRV_VPU_RST`.
- Consumers depend on AMDGPU register access helpers and token-pasting macros that expect the exact register prefix, field name, `__SHIFT`, and `_MASK` spelling.
- The constants are bound to the NBIO 7.2.0 ASIC register specification. Similar NBIO/NBIF version headers exist but are not interchangeable unless the register database says their layouts match.
- Runtime behavior depends on NBIO, PCIe, SMN, GMI/GSI, ATHUB, SHUB, power-management, RAS/error-handling, SR-IOV, and reset sequencing code outside this generated header.
- Hardware access policy is not represented here. Read-only, write-one-to-clear, sticky, strap, reset-sensitive, and power-gated field semantics must come from the register spec and callers.

## Risks And Invariants

- Macro spelling is ABI-like for in-tree driver code. Renaming a register or field macro can break token-pasting users at compile time.
- Shift/mask pairs must remain consistent with each other and with the hardware register database. A wrong width or offset can silently corrupt unrelated bits during read/modify/write operations.
- Many macros are repeated by device, function, endpoint, virtual channel, or virtual-wire set. Generator or manual copy errors may be hard to detect because adjacent fields often compile and look plausible while selecting the wrong function or bit.
- Status/clear fields require access-semantics awareness. Treating `CLEAR_*`, `*_ERR_CLR`, reset, trigger, or strap bits like ordinary configuration fields can lose error state, trigger unwanted hardware actions, or perturb reset sequencing.
- Reset and clock-gating macros are especially sensitive. Bad use of `HARD_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, `NBIF_MGCG_CTRL_LCLK`, or `NBIF_DS_CTRL_LCLK` can affect PCIe reachability, endpoint function state, power management, or register access itself.
- Multi-field packed registers require preserving unrelated fields. Examples include DMA attribute overrides, perf counter controls, GSI arbitration, virtual-wire controls, credit allocations, interrupt urgent modes, and reset-control words.
- This file should be treated as generated ASIC data. Manual edits should be validated against the authoritative register source or regenerated output, not inferred only from neighboring bit patterns.

## Unresolved Cross-Chunk References

- Lines before 46448 contain the beginning of `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL` and the earlier `nbio_nbif0_rcc_dwn_dev2_RCCPORTDEC` registers, so this chunk starts mid-register.
- Lines after 48790 contain the remaining `BIF_GFX_DRV_VPU_RST` fields and masks plus later `bif_rst` reset registers such as the rest of driver-mode reset handling. This chunk cannot validate that register family completely.
- The exact offsets and base indices for every register are outside this chunk in `nbio_7_2_0_offset.h`.
- Runtime users that decide when to program these bits are outside the range. Reset ordering, FLR behavior, write-one-to-clear requirements, virtual-wire trigger timing, power-gating sequencing, and performance-counter programming policy must be resolved in NBIO/AMDGPU implementation files and the hardware specification.
- The generator inputs/register database are not present in this chunk, so reserved-bit gaps, access permissions, reset defaults, and hardware errata cannot be proven from this slice alone.
