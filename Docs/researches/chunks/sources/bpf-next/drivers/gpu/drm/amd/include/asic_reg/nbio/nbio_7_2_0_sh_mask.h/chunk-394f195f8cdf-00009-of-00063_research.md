## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial view of an AMDGPU NBIO 7.2.0 ASIC register mask header. The visible code is entirely preprocessor definitions: register-field shift constants and bit masks for PCIe/CCIX/NBIO configuration space, mostly under `BIFPLR1_*` and `BIFPLR2_*`.

Purpose: provide symbolic bitfield definitions for low-level driver code that reads or writes NBIO/PCIe registers. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, allowing callers to extract, compose, or update individual hardware fields without hard-coded bit arithmetic.

Important visible areas:
- `BIFPLR1_PCIE_CCIX_*`: CCIX capability headers, ESM capability/status/control, required/optional ESM data-rate support, 20GT/25GT per-lane equalization presets, and optimized TLP format control.
- `BIFPLR2_*`: PCI/PCIe bridge configuration fields, including vendor/device IDs, command/status, class codes, bus numbering, memory/prefetchable/IO windows, interrupt/bridge controls, capability list pointers, MSI, SSID, and vendor-specific capabilities.
- PCIe capability blocks: `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root control/status, PCIe 2.0 capability extensions, lane equalization controls, ACS, multicast, L1 PM sub-states, DPC, DLF, PHY 16GT, margining, and ESM capability bitmaps.
- Error handling definitions: AER uncorrectable/correctable status, mask, severity, header logs, root error command/status/source ID, DPC and RP PIO error/status/mask/severity/syserror/exception logs.
- Repeated per-lane blocks: lanes 0-15 for PCIe equalization, 16GT equalization presets, 20GT/25GT ESM presets, and margining lane control/status. These are structurally identical with lane-numbered names.

Dependencies are implicit: this header depends on C preprocessor inclusion by AMDGPU driver implementation files and on companion register offset headers that define register addresses. This chunk only defines shifts/masks, not addresses, types, accessors, or helper macros.

Integration role: hardware-facing AMDGPU/NBIO code can combine these masks with register read/write helpers to configure PCIe link behavior, power management, error reporting, hotplug/root-port behavior, ESM/CCIX features, lane equalization, and debug/status capture. It is ABI/binary-tooling relevant because the numeric masks encode hardware register layout; changing them changes driver interaction with the GPU/PCIe hardware.

Risks:
- This appears generated or mechanically derived from hardware specs; manual edits are high risk.
- Many field names are similar but not interchangeable, especially status vs mask vs severity registers where names contain repeated `MASK_MASK`.
- Some fields use 16-bit masks, others 32-bit masks; callers must match register width and not blindly apply full-width operations.
- Reserved fields are explicitly defined in several registers; writing reserved bits could be unsafe unless hardware documentation says otherwise.
- Per-lane repeated definitions invite copy/paste mistakes when adding or auditing adjacent lanes.

Study notes:
- Treat `__SHIFT` as the right-shift amount after masking, and `_MASK` as the raw register bit mask.
- For multi-bit fields, value composition should normally be `(value << SHIFT) & MASK`.
- The visible chunk is declarative data, not executable logic; correctness depends on correspondence with silicon documentation and companion offset headers.
- Useful landmarks for navigation are comment headers like `//BIFPLR2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` and `// addressBlock: nbio_pcie0_bifplr2_cfgdecp`.
