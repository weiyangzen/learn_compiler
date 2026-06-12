# Chunk Research: chunk_271b4e8fb55e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 7327-9855

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header slice. It contains preprocessor-only register-field metadata: no C functions, structs, enums, storage definitions, or runtime statements. The range covers 2,110 `#define` entries across roughly 392 register groups.

The chunk starts in the tail of the `BIF_CFG_DEV0_EPF0_VF7` PCI configuration field definitions, immediately after the missing `MSIX_MSG_CNTL` shifts and `MSIX_TABLE_SIZE` mask. It then covers the full `nbif_bif_cfg_dev0_epf1_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF1`, several `BIF_BX` and `RCC_*` address blocks, most of the `nbif_bif_bx_BIFDEC1` block, and ends in the first two shift definitions of `RCC_DEV0_0_RCC_BACO_CNTL_MISC`.

## APIs And Data Defined

The public API surface is the conventional generated register-field contract used by AMDGPU headers:

- For each field, `<REGISTER>__<FIELD>__SHIFT` gives the bit start.
- For each field, `<REGISTER>__<FIELD>_MASK` gives the packed mask.
- These names are consumed by token-pasting helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, and by direct bit operations with `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

The visible macro families are:

- `BIF_CFG_DEV0_EPF0_VF7_*` tail fields for MSI-X table/PBA placement, vendor-specific extended capability headers, AER uncorrectable/correctable status, mask, severity, header logs, TLP prefix logs, and ARI capability/control. This is only the end of the VF7 block; the VF7 standard config-space and early MSI/MSI-X fields are outside this chunk.
- `BIF_CFG_DEV0_EPF1_*` fields for one complete endpoint function config-space block. It includes standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, ROM BAR, interrupt line/pin), PCI PM capability fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific fields, device serial number, AER, resizable BAR, power budget, dynamic power allocation, secondary PCIe, lane equalization for lanes 0-15, ACS, PASID, LTR, ARI, SR-IOV, and VF resizable BAR fields.
- `BIF_BX_PF0_*` indirect index/data fields for MM and RSMU access in the `nbif_bif_bx_pf_SYSPFVFDEC` block. These define 31-bit index/address fields, write-enable behavior, indirect access flags, and 32-bit data payload masks.
- `BIF_BX0_PCIE_*`, `BIF_BX0_*_SCRATCH_*`, `BIF_BX0_GFX_MMIOREG_CAM_*`, `BIF_BX0_DRIVER_SCRATCH_*`, `BIF_BX0_FW_SCRATCH_*`, and `BIF_BX0_SBIOS_SCRATCH_*` fields in the `nbif_bif_bx_SYSDEC` block. These describe indirect PCIe index/data windows, BIOS/SBIOS/driver/firmware scratch registers, and graphics MMIO register CAM address/remap/control fields.
- `RCC_DWN_DEV0_0_*`, `RCC_DWNP_DEV0_0_*`, and `RCC_EP_DEV0_0_*` fields covering downstream, downstream-port, and endpoint-side PCIe control/status/strap registers. These include link/control fields, retry/timeout/error controls, LTR message fields, DPA substate power allocation, interrupt status/clear/enable bits, requester ID fields, and RX/TX control bits.
- `BIF_BX0_*` fields in the `nbif_bif_bx_BIFDEC1` block. These include BIF straps, MM indirect-access control, bus control, scratch registers, reset enables, interrupt control, CLKREQ pad control, feature-control bits, HDP atomic limits, doorbell control and interrupt control, framebuffer read/write enable, RAS interrupt vector selection, VF master/slave transaction pending bitmaps, BACO control and exit timers, memory-type control, HDP flush remap addresses, BIF ring buffer control/pointers/writeback address fields, mailbox index, MP1 interrupt state, and pad controls.
- A small opening of `RCC_DEV0_0_*` in `nbif_rcc_dev0_BIFDEC1`: `RCC_ERR_INT_CNTL__INVALID_REG_ACCESS_IN_SRIOV_INT_EN` and the first two shifts for `RCC_BACO_CNTL_MISC`.

The paired offset declarations are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`. Examples visible there include `cfgBIF_CFG_DEV0_EPF1_COMMAND` at `0x0004`, `cfgBIF_CFG_DEV0_EPF1_PCIE_ACS_CAP` at `0x02a4`, `cfgBIF_CFG_DEV0_EPF1_PCIE_SRIOV_CONTROL` at `0x0338`, `cfgBIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR1_CNTL` at `0x04c8`, `regBIF_BX0_PCIE_INDEX` at `0x000c`, `regBIF_BX0_PCIE_DATA` at `0x000d`, `regBIF_BX0_INTERRUPT_CNTL` at `0x00f1`, `regBIF_BX0_INTERRUPT_CNTL2` at `0x00f2`, `regBIF_BX0_BIF_DOORBELL_INT_CNTL` at `0x00fe`, `regBIF_BX0_BIF_FB_EN` at `0x0100`, `regBIF_BX0_BACO_CNTL` at `0x010b`, `regBIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` at `0x012d`, `regBIF_BX0_REMAP_HDP_REG_FLUSH_CNTL` at `0x012e`, `regBIF_BX0_BIF_RB_CNTL` at `0x012f`, and `regBIF_BX0_MAILBOX_INDEX` at `0x0135`.

## Control Flow

There is no direct control flow in this header chunk. The control-flow impact comes from C files that include `nbif_6_3_1_sh_mask.h` and use these macros to compose register values before MMIO reads/writes.

Visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` include:

- `nbif_v6_3_1_remap_hdp_registers()` writes `regBIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` and `regBIF_BX0_REMAP_HDP_REG_FLUSH_CNTL`, whose address fields are defined in this chunk.
- `nbif_v6_3_1_mc_access_enable()` writes `regBIF_BX0_BIF_FB_EN` with `BIF_BX0_BIF_FB_EN__FB_READ_EN_MASK` and `BIF_BX0_BIF_FB_EN__FB_WRITE_EN_MASK` to enable or disable framebuffer read/write access.
- `nbif_v6_3_1_ih_control()` writes `regBIF_BX0_INTERRUPT_CNTL2`, reads `regBIF_BX0_INTERRUPT_CNTL`, updates `IH_DUMMY_RD_OVERRIDE` and `IH_REQ_NONSNOOP_EN`, and writes the register back.
- `nbif_v6_3_1_get_pcie_index_offset()` and `nbif_v6_3_1_get_pcie_data_offset()` return offsets for `regBIF_BX0_PCIE_INDEX`/`DATA` or PF0 RSMU index/data windows depending on IP version.
- `nbif_v6_3_1_set_ras_err_event_athub_irq_state()` updates `BIF_BX0_BIF_DOORBELL_INT_CNTL__RAS_ATHUB_ERR_EVENT_INTERRUPT_DISABLE`.
- `nbif_v6_3_1_handle_ras_err_event_athub_intr_no_bifring()` reads `BIF_BX0_BIF_DOORBELL_INT_CNTL__RAS_ATHUB_ERR_EVENT_INTERRUPT_STATUS`, sets the corresponding clear bit, and invokes the RAS global ISR path.

Similar BIF_BX0 field use appears in neighboring NBIO/NBIF implementations such as `nbio_v4_3.c`, `nbio_v7_2.c`, `nbio_v7_9.c`, and `rascore/ras_nbio_v7_9.c`, showing that these generated names are part of a shared register-programming pattern across AMD NBIO generations.

## State And Data Effects

The chunk itself has no mutable state. In consumers, the macros define the exact bits used to access hardware state:

- EPF1 PCI config fields describe software-visible PCI identity, command/status enablement, BAR apertures, MSI/MSI-X programming, PCIe link/device controls, AER error state, ACS/PASID/LTR/ARI capability/control, SR-IOV VF layout, and VF resizable BAR controls.
- AER fields group status, mask, severity, first-error pointer, ECRC controls, multi-header logging controls, TLP header logs, and TLP prefix logs. Incorrect use can change error reporting, masking, or diagnosis behavior.
- ACS, PASID, ARI, SR-IOV, and VF resizable BAR fields affect virtualization/isolation semantics and the PCIe configuration surface exposed to PF/VF software.
- `BIF_BX0_BIF_FB_EN` controls whether NBIF permits framebuffer reads and writes.
- `BIF_BX0_INTERRUPT_CNTL` and `BIF_BX0_INTERRUPT_CNTL2` affect interrupt handling, dummy reads, non-snoop request behavior, and the dummy-read address.
- `BIF_BX0_BIF_DOORBELL_CNTL` and `BIF_BX0_BIF_DOORBELL_INT_CNTL` describe doorbell self-ring, translation checking, monitor, status, clear, enable, and disable bits, including RAS controller and ATHUB error-event interrupts.
- `BIF_BX0_BACO_CNTL` and `BIF_BX0_BIF_BACO_EXIT_TIMER*` define BACO enable, dummy enable, power-off, reset-interrupt mask, mode, RCU config-done, power-good, auto-exit, and several exit-timing fields.
- `BIF_BX0_BIF_RB_*` fields define BIF ring buffer enablement, size, writeback, translation, overflow clearing, base, read pointer, write pointer, and writeback address state.
- `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL` fields can affect LTR message behavior; `nbif_v6_3_1_program_ltr()` consumes this register's masks outside this header chunk's runtime context.

## Dependencies

- The generated naming convention is a hard dependency. `REG_SET_FIELD(value, BIF_BX0_INTERRUPT_CNTL, IH_REQ_NONSNOOP_EN, x)` expects exactly `BIF_BX0_INTERRUPT_CNTL__IH_REQ_NONSNOOP_EN_MASK` and `BIF_BX0_INTERRUPT_CNTL__IH_REQ_NONSNOOP_EN__SHIFT`.
- Register addresses and base indices are not in this file; they are provided by `nbif_6_3_1_offset.h`.
- Driver consumers depend on AMDGPU SOC15 MMIO helpers and on hardware IP-version branching in files such as `nbif_v6_3_1.c`.
- The PCI config-space `cfgBIF_CFG_DEV0_EPF1_*` masks depend on conventional PCI/PCIe capability layout. Many registers have 8-bit or 16-bit masks while others are 32-bit config DWORD fields.
- The chunk is contiguous with earlier and later portions of the same generated header. Several register groups at both boundaries are incomplete in this requested line range.

## Risks And Invariants

- Shift/mask consistency is the primary invariant. A field's mask must cover the same bit range implied by its shift and width, or token-pasting helpers will silently corrupt neighboring bits.
- Many fields are security- or isolation-sensitive: `COMMAND` bus mastering/memory-space bits, ACS controls, PASID controls, SR-IOV controls, VF BARs, doorbell translation/self-ring bits, and invalid SR-IOV register access interrupts.
- Several masks occupy high bits, including `0x80000000L` fields such as timeout/auto-exit/overflow controls. These must remain unsigned-safe in call sites that combine or compare `u32` values.
- PCIe AER status, mask, and severity registers repeat similar field names with different suffixes. Mixing status, mask, and severity macros would compile but program the wrong register semantics.
- EPF1 MSI/MSI-X fields include overlapping offsets in the offset header for 32-bit and 64-bit MSI layouts. The masks in this chunk are correct only when paired with the intended config-space interpretation.
- Repeated lane equalization fields for lanes 0-15 must stay structurally identical except for the lane number; hand edits risk lane-specific drift.
- `BIF_BX0_BIF_DOORBELL_INT_CNTL` combines status bits, clear bits, enable bits, and disable bits in one register. Read-modify-write consumers must avoid preserving stale clear bits or accidentally disabling interrupt delivery.
- `BIF_BX0_BIF_RB_CNTL` combines enable, size, writeback, arbitration, FLR reset behavior, and overflow clear. Consumers need to treat write-one-to-clear or pulse-style bits carefully if the hardware defines them that way.
- This is a generated header. Cosmetic renames or value reformatting can break generated-code parity and out-of-tree code even when numeric values appear equivalent.

## Unresolved Cross-Chunk References

- Lines before 7327 contain the start of `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL` and the early VF7 PCI/MSI definitions. This chunk begins with only the trailing `MSIX_FUNC_MASK_MASK` and `MSIX_EN_MASK`.
- The full `BIF_CFG_DEV0_EPF0_VF7` block begins in earlier chunks; only its tail is visible here.
- Lines after 9855 contain the masks for `RCC_DEV0_0_RCC_BACO_CNTL_MISC` and the rest of the `nbif_rcc_dev0_BIFDEC1` block. This chunk ends after the two `RCC_BACO_CNTL_MISC` shifts and before their masks.
- The include guard, license preamble, and top-level generated-file context are outside this range.
- Hardware semantics such as exact reset values, access types, write-one-to-clear behavior, and whether a field is PF-only/VF-visible are not encoded in this shift/mask header.
- The source generator or register database that produced these constants is not present in the chunk, so this report can validate local structure and consumer patterns but not the upstream reason for each field.
