## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register bitfield header. It defines `*_SHIFT` and `*_MASK` constants for MMIO/register fields used by driver code to compose, extract, and test values in NBIF/BIF/PCIe-related registers. There are no functions or types here, only preprocessor constants.

Important visible groups:

- `BIF_CFG_DEV0_SWDS_LANE_{5..15}_MARGINING_LANE_{CNTL,STATUS}`: repeated PCIe lane margining fields for receiver number, margin type, usage model, and payload/status payload.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data aperture fields.
- `RCC_STRAP0_*` and `RCC_STRAP1_*`: strap configuration fields for BIF and PCIe downstream/device ports, including Gen2/Gen3/Gen4 enable/disable, ASPM/LTR timing, ACS/AER/ARI, SR-IOV, PASID, ATS, MSI/MSI-X, BAR sizing, power budgeting, function enablement, and class/device/subsystem IDs.
- `RCC_EP_DEV0_0_*`: endpoint PCIe controls, interrupt enable/status bits, LTR transmit controls, DPA capability/substate power allocation, RX/TX behavior, requester ID, AER/error reporting, and link speed strap bits.
- `RCC_DWN_DEV0_0_*` and `RCC_DWNP_DEV0_0_*`: downstream port PCIe control, hidden-register decode, FLR behavior, error control, RX ignore bits, link speed control, and link bandwidth notification.
- `RCC_DEV0_0_RCC_*`: common RCC controls for VDM support, margining parameters, bus control, feature/error handling, link down entry/exit, requester ID restore, LTR latency, and arbitration.
- `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`: BME/DMA and unsupported atomic-operation status/clear fields.
- Doorbell, HDP flush, mailbox, VM/HV mailbox, and shadow PCI config fields: used for GPU/host coherency, message passing, and shadowed bridge config state.

Dependencies are implicit: consumers need the corresponding register address header and AMDGPU register access helpers/macros to read/write actual registers. This file supplies only field layout metadata.

Integration role: this is ABI/hardware-facing source. The literal masks and shifts encode the NBIO 2.3 register contract, so other AMDGPU code can avoid hard-coded bit math when programming PCIe, SR-IOV, BARs, mailbox, doorbell, HDP flush, and error-reporting behavior.

Risks:

- Any incorrect mask/shift can silently program the wrong hardware bit.
- Many fields are repeated across devices/functions/strap banks; copy/paste or generator errors are hard to spot manually.
- Some masks are narrow 16-bit style (`0x00F0L`, `0x001FL`) while most are 32-bit; consumers must still use the correct register width.
- The chunk begins mid-definition, so the first visible line may be incomplete due to chunk boundary.

Study notes: treat names as structured metadata: `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For extracting a value, mask first then shift right; for setting, shift left then mask. The most relevant conceptual areas in this chunk are PCIe capabilities/straps, SR-IOV/PASID/ATS configuration, link power management, error masking/reporting, and GPU-host synchronization paths such as HDP flush and mailbox registers.
