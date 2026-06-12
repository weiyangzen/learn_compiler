# Chunk Research: chunk_7a24c79111ee_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 56957-59434

## Scope

This chunk is a middle slice of AMD NBIO 4.3.0 generated register bitfield definitions. It contains C preprocessor constants for register field shifts and masks, not executable code. The range begins inside the `BIF_ATOMIC_ERR_LOG_DEV0_F3` field list and ends inside the `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` field list, so it is not a syntactically or semantically complete header section by itself.

The visible range contains 2,135 `#define` lines. Most macros follow the generated contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.
- Comment lines name logical registers or address blocks, for example `//BIFL_RAS_CENTRAL_CNTL` and `// addressBlock: nbio_nbif0_bif_bx_SYSDEC`.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMDGPU NBIO and PCIe register access code. The macros are compile-time constants and are usually paired with address/register-offset definitions from neighboring generated headers.

Major visible register families:

- BIF atomic, DMA, PASID, and BME error logging: `BIF_ATOMIC_ERR_LOG_DEV0_F3`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, and later PF-scoped `BIF_BX_PF1_BIF_BME_STATUS` and `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`.
- NBIF virtual-wire and timeout controls: `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, `NBIF_SDP_VWR_*`, `NBIF_SHUB_TODET_*`, and sync-flood enable/status fields.
- NBIF clock, deep-sleep, master, credit, and performance controls: `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1/2`, `BIFC_*_POOLCRED_ALLOC`, `DISCON_HYSTERESIS_HEAD_CTRL`, `BIFC_EARLY_WAKEUP_CNTL`, and high 16-bit performance counter fields.
- BIFL RAS control/status: central RAS control/status, four leaf control registers, four leaf status registers, IOHUB interrupt control, and virtual-wire interrupt trigger fields.
- RCC downstream/downstream-port/endpoint/device PCIe controls: `RCC_DWN_DEV0_2_*`, `RCC_DWNP_DEV0_2_*`, `RCC_EP_DEV0_2_*`, and `RCC_DEV0_*` registers for error handling, RX/TX behavior, DPA, LTR, VDM, PCIe margining, GPUIOV, host VM, peer ranges, bus/device-function lists, link control, requester ID restore, and arbitration.
- BIF BX system and decode registers: PCIE index/data windows, BIOS/SBIOS/driver/firmware scratch registers, MMIO CAM address/remap entries, bus control, reset, interrupt, clock request pad, feature control, doorbell, frame-buffer enable, pending transaction, memory type, and graphics address LUT controls.
- SR-IOV-like per-VF control/status bitmaps: `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, and matching status registers for VF0 through VF30.
- PF1 doorbell and HDP coherency controls: doorbell self-ring GPA aperture base/low/control, HDP flush/invalidate controls, and GPU HDP flush request/done bitmaps for CP, SDMA, and reserved engines.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow appears only in consuming driver code that includes this header, computes register values with these macros, then reads or writes hardware registers through AMDGPU register access helpers.

The implicit data flow pattern is:

1. Driver code reads a 32-bit register or prepares a 32-bit value.
2. A field value is positioned using the corresponding `__SHIFT`.
3. The result is constrained or extracted with the corresponding `_MASK`.
4. The final value is written to NBIO/BIF/RCC hardware, or a register value is decoded into status/error state.

Several register groups encode clear/status or request/done flows even though no code is present. Examples include PASID clear bits, atomic error clear bits, RAS interrupt clear/disable/status bits, doorbell interrupt clear/status bits, and `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` paired with `BIF_BX_PF1_GPU_HDP_FLUSH_DONE`.

## State

The macros themselves do not allocate storage or mutate software state. They describe hardware state and control surfaces:

- Error state: unsupported atomic operations, DMA/MP4 errors, PASID errors, poisoned/completion/UR/timeout-related PCIe errors, RAS event detection, and interrupt status.
- Power/link state: LCLK clock gating and deep-sleep enables, early wakeup, link down entry/exit, LTR switch latency, DPA power allocation, BACO request disables, S5 memory power control, and pad controls.
- Addressing and virtualization state: config aperture size/base, XDMA bounds, GPUIOV regions, host VM enable, console IOV VF offsets/stride, peer register ranges, peer FB offsets, bus/device/function lists, VF register-write/doorbell/FB enable and status bitmaps.
- Data-path and ordering state: pool credit allocation by virtual channel, BIF bus coherency/flush behavior, HDP atomic outstanding limits, request/cpl endpoint disables, MSI/MSI-X pending behavior, requester ID fields, and memory/doorbell transaction checks.
- Interrupt state: IH dummy read behavior, generated IH interrupt enable, RAS interrupt vector selection, doorbell/RAS/timeout interrupt enable/disable/clear/status controls, and MP1 interrupt control.

## Dependencies

Visible dependencies are preprocessor-level only:

- Consumers must include this generated header where register field names are required.
- Register addresses are not defined in this slice; these shift/mask macros depend on separate offset/address definitions elsewhere in the same generated ASIC register set.
- Field-update helpers in AMDGPU commonly require both the mask and shift constants to build or decode register values. This chunk provides the bit layout but not the helper macros or MMIO accessors.
- The definitions assume 32-bit register fields, with masks represented as `L`-suffixed integer constants. Multi-register values are represented by separate high/low registers rather than wider C types.

## Risks And Invariants

- The chunk starts after the `//BIF_ATOMIC_ERR_LOG_DEV0_F3` marker and omits the final mask for `CLEAR_UR_ATOMIC_NR_DEV0_F3`, which is likely in a neighboring line/chunk. Consumers need the complete register field set from the full header.
- The chunk ends after `BIF_BX_PF1_GPU_HDP_FLUSH_DONE__RSVD_ENG1_MASK`; the remaining reserved-engine masks continue in the next lines, so this output must not be treated as a complete register description.
- Macro spelling is part of the ABI between generated headers and driver code. Renaming a register or field macro can break builds even if the numeric value is unchanged.
- Mask/shift pairs must remain aligned. A wrong shift with a correct mask, or vice versa, silently targets the wrong hardware bits.
- Several fields are write-one-clear or enable/disable/status-style controls. Misuse by consumers can clear error evidence, suppress RAS/PCIe interrupts, disable VF access, or leave HDP flush handshakes incomplete.
- Per-VF bitmaps expose VF0 through VF30 with bit positions 0 through 30. There is no VF31 enable bit in the visible `VF_REGWR_EN` and related groups; bit 31 is used for another semantic in `VF_DOORBELL_EN` (`VF_DOORBELL_RD_LOG_DIS`). Consumers must not extrapolate a uniform 32-VF bitmap without checking the register definition.
- Address aperture, peer range, requester ID, LUT, and doorbell GPA fields are security-sensitive because they influence host/GPU address translation and virtualization boundaries.
- The generated file has no local validation. Numeric correctness depends on the upstream register database/generator and on matching this `nbio_4_3_0` header with the correct ASIC generation.

## Unresolved Cross-Chunk References

- The beginning of `BIF_ATOMIC_ERR_LOG_DEV0_F3` and the previous `DEV0_F2` atomic error block are outside the requested range.
- The end of `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` is outside the requested range; masks after `RSVD_ENG1` are not visible here.
- Register offset definitions, base addresses, and any `mm*`/`ix*` register names that pair with these masks are outside this chunk.
- Consuming AMDGPU code that reads or writes these fields is outside this header slice, so exact runtime call paths cannot be proven from this chunk alone.
- The generator or source register database for `nbio_4_3_0_sh_mask.h` is not visible here; manual derivation of reserved fields, access permissions, reset values, and write-one-clear behavior remains unresolved.
