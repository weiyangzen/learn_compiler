## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial view of a generated AMDGPU NBIO 7.2.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These constants are consumed by driver code to pack, extract, set, clear, or poll hardware MMIO/config-space register fields without hard-coded bit arithmetic.

Important visible register groups:

- `BIF_BX0_*`: BIF/NBIF controls for interrupt vector selection, master/slave transaction pending status, memory PHY mode, graphics address LUT enable/address entries, HDP flush remap addresses, and BIF ring-buffer control/base/read/write pointer fields.
- `BIF_BX_PF0_*`: PF0-specific PCIe/BIF controls, including BME status, atomic error logging, doorbell self-ring GPA aperture base/control, HDP coherency flush/invalidate controls, GPU HDP flush/invalidate request and done bitmaps, transaction pending bits, and LUT bypass.
- `RCC_DEV0_EPF0_0_GFXMSIX_*`: MSI-X vector table fields for vectors 0-3, including low/high message address, message data, mask bit, and pending-bit-array fields. Repeated `_1` and `_2` variants indicate multiple mirrored/instance-specific vector table registers in this address block.
- `GDC0_*`: GDC/NBIF controls for SDP port behavior, SHUB register interface, SOCCLK credit/pool controls, doorbell ranges for SDMA/IH/VCN/RLC, ATDMA arbitration, doorbell fencing, 64-bit doorbell disable bits, SHUBCLK DPM controls, and read/write DPM counters.
- `OBFF_EMU_CFG_*` and `HST_CLK*_*_CNTL`: system-hub direct controls for OBFF emulation/urgent behavior and FLR/link-reset response enables per host clock/switch/client lane naming.
- `GDCSOC_*`, `GDCSHUB_*`, `GDCNIC_*`: RAS/error-response controls and central/leaf status/control fields. These expose poison/parity/error-event detection, propagation, egress-stall propagation, read-response force/bypass/accumulation controls, and per-leaf status.
- `SHUB_*`: reset control fields for PF FLR reset, link reset, hard/soft reset, SDP port reset, and related SHUB reset domains.
- `BIF_CFG_DEV0_RC0_*`: PCI/PCIe root-complex configuration-space fields, including vendor/device IDs, command/status, bridge bus/memory/io windows, PM capability, PCIe capability, device/link/slot/root controls and status, MSI, SSID, MSI mapping, vendor-specific and VC enhanced capabilities, device serial number, AER uncorrectable/correctable status/mask/severity, AER header/TLP prefix logs, secondary PCIe capability, and per-lane equalization controls.

Dependencies are purely preprocessor-level: this chunk declares constants but no functions, types, or includes are visible. Integration depends on matching address/register-name headers elsewhere; these `_SHIFT`/`_MASK` macros are useful only when paired with actual register offsets and AMDGPU register access helpers.

Risks and maintenance notes:

- This is ABI/hardware-contract data. A wrong mask or shift can silently corrupt hardware programming, interrupt routing, reset behavior, PCIe capability reporting, or error handling.
- Many fields are write-one-to-clear, enable, status, reset, or error-mask style by name; callers must know register semantics beyond the mask value.
- Several names intentionally repeat across instances and leaves; mechanical edits are risky because nearby definitions differ only by block prefix, leaf number, vector number, or suffix.
- Masks vary between 8/16/32-bit PCI config fields and full MMIO words; callers should preserve access width and avoid assuming all fields are 32-bit despite many masks using `L`.
- The chunk starts and ends mid-file, so header guards, includes, and the complete lane/equalization series are not visible here.
