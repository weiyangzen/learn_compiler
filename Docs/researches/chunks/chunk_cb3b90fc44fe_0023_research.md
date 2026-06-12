# Chunk Research: chunk_cb3b90fc44fe_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 54411-56956

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header slice. It contains C preprocessor constants and register/address-block comments only. There are no functions, structs, variables, runtime statements, branches, loops, or conditional compilation blocks in this range.

The range starts in the middle of the PCIe MSI-X vector table at the `PCIEMSIX_VECT232_CONTROL` mask bit, then covers MSI-X vectors 233-255, PBA registers 0-7, the `nbio_nbif0_rcc_strap_rcc_strap_internal` strap block, the `nbio_nbif0_bif_rst_bif_rst_regblk` reset/interrupt/D-state block, most of the `nbio_nbif0_bif_misc_bif_misc_regblk` control/status block, and ends at the first shift field of `BIF_ATOMIC_ERR_LOG_DEV0_F3`.

## APIs And Data Defined

The public surface in this chunk is 2,131 `#define` constants spanning 244 visible register names. Each macro name encodes a register, field, and whether the literal is a bit shift or mask:

- `_SHIFT` constants provide the starting bit position for a hardware register field.
- `_MASK` constants provide the corresponding bit mask as an `L`-suffixed hexadecimal literal.
- Full 32-bit fields use masks such as `0xFFFFFFFFL`; packed byte lanes use masks such as `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`; high flags use masks such as `0x80000000L`.

Major groups in this chunk:

- `PCIEMSIX_VECT232_CONTROL` and `PCIEMSIX_VECT233_*` through `PCIEMSIX_VECT255_*`: MSI-X table entry field definitions. Each complete vector has low message address bits (`MSG_ADDR_LO` at shift 2, mask `0xFFFFFFFCL`), high message address, message data, and a one-bit mask control. Vector 232 is only represented by the control mask bit because the range begins mid-vector.
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`: 32-bit pending-bit array lanes for MSI-X vectors.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`: downstream/device-0 port strap fields for device IDs, subsystem IDs, ARI/ACS/AER, completion abort reporting, interrupt pin, E2E prefix handling, max payload/link width, DSN/ECRC/extended tags, virtual channel support, received error logging, Gen2/Gen3/Gen4/Gen5 compliance and enablement, latency/ASPM attributes, LTR, MSI, reset behavior, OBFF, lane equalization presets, power management support, atomic capability, power budget data, ACS peer-to-peer policy, 10-bit tags, TPH, target link speed, BAR numbering, ATRS, PASID capability, ATS range, ACPI power state, serial number, DOE support, and miscellaneous no-ops/comment-only register slots for dev1/dev2 port straps.
- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`: BIF-wide straps for Gen3/Gen4/Gen5 disable/kill controls, ROM validation, VGA and BIOS ROM pins, memory aperture sizing, PX capability, MSI payload behavior, error ignore policies, PME compliance, quick simulation, link-down reset, ROM strap validity, margining and DLF controls, SWUS aperture attributes, AP enablement, indirect-access disable bits, DMA-drop-on-linkdown policy, ACS hide behavior, power-gating firmware interlock, LTR/ASPM policy, GFXAZ power-state interlock, power-brake deglitching, VLINK timers, SMN error status/data policy, emergency power reduction, and PHY 16GT/32GT enables.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, `RCC_DEV0_EPF2_STRAP*`, and `RCC_DEV0_EPF3_STRAP*`: endpoint/function strap fields for device and revision IDs, function enable, D1/D2 support, SR-IOV VF IDs/page sizes/total VFs/mapping mode, 64-bit BAR disable, resize BAR, PASID width and permissions, MSI/MSI-X capabilities, ARI/AER/ACS/ATS/DPA/VC/FLR/PME/DOE enables, subsystem/vendor/class codes, power enable, clock PM, RTR timing, ATS invalidate queue depth, doorbell/ROM/IO/memory/register aperture sizes, VGA disable, page request capability, VF register protection, GPUIOV VSEC revision, aux current/power, and aperture enable flags. Comment-only placeholders for many EPF4-EPF7 and dev1/dev2 EPF strap registers are present without macros in this chunk.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, and `BIF_GFX_DRV_VPU_RST`: reset field definitions for DSPT/EP config and private resets, sticky reset variants, SDP port resets, strap reset/reload, core resets, S5 resets, and driver-mode PF/VF resets.
- `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, and `BIF_RST_MISC_CTRL3`: reset behavior controls/status for error status retention, driver reset mode/config masks, reset bit auto-clear, link reset grace modes/timeouts/timer selectors, SR-IOV VF save policy, dummy DMA response behavior, link-reset transaction-idle status, PME turnoff timeout/mode, and strap reload delays.
- `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF3_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, and `DEV0_PF0_D3HOTD0_RST_CTRL` through `DEV0_PF3_D3HOTD0_RST_CTRL`: per-PF reset controls for FLR and D3hot-to-D0 events, including PF/VF config/private/sticky enables, soft-PF variants, FLR-twice and grace controls, dummy response status fields, and PF reset trigger bits.
- `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, and `BIF_PF_DSTATE_INTR_STS/MASK`: reset, FLR, D3hot-to-D0, PME turnoff, port D-state, and per-PF D-state interrupt status/mask fields.
- `BIF_DEV0_PF0_DSTATE_VALUE` through `BIF_DEV0_PF3_DSTATE_VALUE` and `BIF_PORT0_DSTATE_VALUE`: target, acknowledgement, and D3-to-D0 reset-needed fields for PF and port D-state tracking.
- Miscellaneous BIF/NBIF controls: `REGS_ROM_OFFSET_CTRL`, `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, `OUTSTANDING_VC_ALLOC`, `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, `BIFC_LC_TIMER_CTRL`, `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_PASID_CHECK_DIS`, `BIFC_SDP_CNTL_0/1/2`, `BIFC_PASID_STS`, `BIFC_ATHUB_ACT_CNTL`, `NBIF_REGIF_ERRSET_CTRL`, `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_STRAP_WRITE_CTRL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `NBIF_PENDING_MISC_CNTL`, `BIF_GMI_WRR_WEIGHT*`, and `NBIF_PWRBRK_REQUEST`.
- Error and performance registers: `BIFC_BME_ERR_LOG_LB`, `BIFC_RCCBIH_BME_ERR_LOG0`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `BIFC_DMA_ATTR_OVERRIDE_DEV0_F6_F7`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `BME_DUMMY_CNTL_0`, `BIFC_PERF_CNTL_0/1`, the low 32-bit MMIO/DMA read/write performance counters, `SMN_MST_*` zero-byte and error-response controls, `BIF_SELFRING_*`, and `BIF_ATOMIC_ERR_LOG_DEV0_F0` through the first field of `BIF_ATOMIC_ERR_LOG_DEV0_F3`.

## Control Flow

There is no executable control flow in this header range. The only organization is textual: address-block comments introduce register regions, register comments introduce a register name, and following `#define` lines enumerate field shifts and masks.

The implied external control flow is in AMDGPU/NBIO code that includes this generated header alongside the matching offset header, reads or writes a 32-bit NBIO register, and uses these constants to pack or extract fields. Sequencing for straps, resets, FLR handling, D-state transitions, MSI-X programming, interrupt masking, polling, and error clearing is not present in this chunk.

## State And Data Effects

This chunk allocates no storage and directly mutates no software or hardware state. The macros describe hardware-visible state that runtime consumers may read or program elsewhere:

- MSI-X table and pending state: vector address/data/control fields and pending-bit array words.
- Strap-derived configuration state: PCIe IDs, capabilities, BAR/aperture sizing, SR-IOV/PASID/ATS/ACS/AER/MSI/MSI-X support, link speed/equalization, power management, error policy, and reset policy.
- Reset and interrupt state: hard/self/driver/FLR/D3hot-to-D0 reset enables, reset status, per-PF reset triggers, reset interrupt masks/status, D-state target/acknowledgement fields, and PME/port-D-state notifications.
- BIF/NBIF control state: ROM offset and BIOS strap overrides, interrupt line configuration, outstanding VC allocation, DMA/GMI/GSI/HST arbitration and ordering policy, BME error logs, DMA attribute overrides, PASID checking/status, SDP disconnect hysteresis, power-gating controls, SMN zero-byte/error-response behavior, self-ring vector routing, INTx/D-state checks, pending-check disables, WRR weights, and power-brake request.
- Error/performance diagnostics: atomic request error logs and clear bits, BME-low log/clear bits, performance event selectors/enables/resets, and low 32-bit read/write counters.

Any side effects happen only when consumers use these constants in register operations. For example, fields named `CLEAR_*`, `*_RST`, `*_MASK`, or `*_REQUEST` likely represent write-sensitive hardware controls, but this header only defines their bit positions and masks.

## Dependencies

This chunk depends on generated naming and value consistency across the NBIO 4.3.0 register headers:

- The companion offset/address header, expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, supplies register addresses or indices. This `_sh_mask` file supplies only shifts and masks.
- AMDGPU register helper macros are expected to combine offset constants with these `_SHIFT` and `_MASK` constants when doing read-modify-write operations.
- Address-block comments such as `nbio_nbif0_rcc_strap_rcc_strap_internal`, `nbio_nbif0_bif_rst_bif_rst_regblk`, and `nbio_nbif0_bif_misc_bif_misc_regblk` imply hardware register regions, but their base addresses and access method are outside this chunk.
- Field semantics are tied to external hardware/interface contracts: PCIe MSI-X, PCIe straps and capabilities, SR-IOV, ATS/PASID/ACS/AER, FLR, D-states, PME, NBIF power gating, SMN transactions, GMI/GSI/SDP arbitration, BME, atomic operations, and performance counters.

No local include directives or helper definitions are visible in this slice.

## Risks And Invariants

- The range starts mid-register. `PCIEMSIX_VECT232_CONTROL__MASK_BIT__SHIFT` and `_MASK` are visible, but the `PCIEMSIX_VECT232_ADDR_LO`, `ADDR_HI`, and `MSG_DATA` definitions are before this chunk.
- The range ends mid-register. Only `BIF_ATOMIC_ERR_LOG_DEV0_F3__UR_ATOMIC_OPCODE_DEV0_F3__SHIFT` is visible; the remaining F3 fields, masks, and following atomic/PASID error log definitions continue after the chunk.
- Shift/mask pairs must remain aligned. A wrong shift can compile cleanly while packing the correct mask at the wrong bit position, and a wrong mask can silently corrupt unrelated hardware fields during read-modify-write.
- Many register families are repeated across vectors, PFs, EPFs, VCs, and function numbers. Copy-generation or consumer typo errors are plausible because names differ mostly by small numeric suffixes such as `VECT233` vs `VECT255`, `PF0` vs `PF3`, `F0_F1` vs `F6_F7`, or `ENTRY0` vs `ENTRY7`.
- Some macro names legitimately contain repeated semantic words, such as `BIF_INST_RESET_INTR_MASK__EP0_LINK_RESET_INTR_MASK_MASK` and `NBIF_PG_MISC_CTRL__NBIF_PG_PCIE_NBIF_LD_MASK_MASK`, where the hardware field name itself ends in `MASK`. Scripts should parse from the final `__SHIFT` or `__MASK` suffix rather than assuming there is only one `MASK` token.
- High-bit masks and full-register masks such as `0x80000000L` and `0xFFFFFFFFL` should be treated by consumers as unsigned 32-bit bit patterns. Signed arithmetic or width assumptions around `long` literals would be risky.
- Strap and reset fields are hardware contract values. Manual edits to literal values, suffixes, or generated naming can change PCIe capability exposure, reset behavior, interrupt delivery, or error handling without producing C compiler errors.
- Comment-only register names for many dev1/dev2 port straps and EPF strap placeholders expose gaps in this generated range. Consumers must not assume every commented register has corresponding field macros in this slice.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the rest of `PCIEMSIX_VECT232_*` and the earlier MSI-X vector definitions.
- Later chunk context is needed for the rest of `BIF_ATOMIC_ERR_LOG_DEV0_F3`, later atomic error logs, DMA/PASID error log/clear registers, and the remaining NBIO 4.3.0 mask definitions.
- The matching offset/index constants are outside this chunk, so exact register addresses, block base offsets, and any indirect access selectors are unresolved here.
- Runtime users of these macros are not visible in this generated header slice. Locking, read-modify-write helpers, reset sequencing, interrupt acknowledgement, polling, hardware workarounds, and ASIC-specific policy must be resolved in consumer source files.
