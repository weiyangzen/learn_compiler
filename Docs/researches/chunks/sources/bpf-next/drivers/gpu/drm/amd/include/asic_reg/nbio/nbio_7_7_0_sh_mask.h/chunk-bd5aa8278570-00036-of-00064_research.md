## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Partial view of a generated AMD GPU NBIO 7.7.0 register bitfield header. The file defines C preprocessor constants for register field shifts and masks, using the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. This chunk is data-only: no functions, structs, enums, or runtime logic are visible.

Purpose: provide exact bit positions and masks for AMD NBIO/BIF/PCIe hardware registers so driver code can compose, extract, and update MMIO/config-space register fields without hard-coded literals.

Important visible register groups:

- `BIF0_SWRST_COMMAND_1` and `BIF0_SWRST_CONTROL_0` through `_6`: software reset commands and reset gating/control bits for PCS lanes, AXI master/slave/internal paths, PCI config, link control, monitor, PHY, strap-valid, and training-hold signals.
- `BIF0_SWRST_EP_COMMAND_0` / `BIF0_SWRST_EP_CONTROL_0`: endpoint reset command/enable fields for config-only, hot reset, link-down reset, and link-disable reset.
- `BIF0_CPM_CONTROL`, `BIF0_CPM_CONTROL_EXT`, `BIF0_LC_CPM_CONTROL_0/1`: clock and power-management controls, including dynamic clock gating, L1/L1.1/L1.2 power gating, idle signals, latency fields, lane/port TXCLK gating, and power-gating state fields.
- `BIF0_SMN_APERTURE_ID_A/B`: SMN aperture identifiers for SMU, PCS, IOHUB, and NBIF.
- `BIF0_PCIE_*`: PCIe RX margining, presence detect, debug, TX tracking, TX power/status, master control, error handling, HIP aperture, fenced SMU PCIe bits, and perf counters.
- `BIFPLR0_1_*`: PCI/PCIe root-port configuration-space style fields under `addressBlock: nbio_pcie1_bifplr0_cfgdecp`, including vendor/device IDs, command/status, bridge windows, power management, PCIe capabilities, MSI, AER, ACS, VC, multicast, L1 PM substates, DPC, and RP PIO error registers.

Dependencies are purely compile-time: consumers need the C preprocessor and integer constants. The `L` suffix marks mask literals as long constants. This header is likely paired with separate register address/offset headers; this chunk only exposes shifts and masks, not register addresses.

Integration role: this is an ABI/hardware contract layer for the AMD DRM driver. Driver code can use these constants to read or write specific NBIO/PCIe fields while preserving other bits. The address-block comment marks a transition from NBIO BIF internal registers to PCIe config-decode registers for a specific BIFPLR instance.

Risks and cautions:

- The chunk begins mid-definition (`e BIF0_SWRST_COMMAND_1...`), so surrounding include guards, file comments, and the first field are unavailable.
- Values are hardware-sensitive; changing any shift or mask can silently break reset sequencing, PCIe link behavior, power management, interrupt routing, or error reporting.
- Many fields are adjacent single-bit lane/port controls; off-by-one errors are especially easy when adding generated entries.
- Some names intentionally look repetitive, such as `BIFPLR0_1_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because both the register and field contain “MASK”.
- Widths vary between 8-bit, 16-bit, and 32-bit PCI/PCIe fields; consumers must avoid assuming all masks describe full 32-bit registers.
- Reserved fields are present, for example `DEVICE_STATUS2`, `SLOT_CNTL2`, and `SLOT_STATUS2`; writing reserved bits may be unsafe without hardware documentation.

Study notes: treat this as generated register metadata, not hand-authored logic. The most useful way to read it is by register block: reset, power management, PCIe transport, PCIe capabilities, error reporting, then DPC/RP PIO. For each field, the mask already encodes width and position; the shift gives the extraction/insertion offset.
