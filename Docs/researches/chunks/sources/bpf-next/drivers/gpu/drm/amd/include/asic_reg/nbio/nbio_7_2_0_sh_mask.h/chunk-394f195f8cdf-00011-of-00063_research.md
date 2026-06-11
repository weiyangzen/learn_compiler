## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to pack, extract, and update PCIe/NBIO configuration registers without hard-coded bit arithmetic.

Important visible symbol groups:

- `BIFPLR3_LANE_*_MARGINING_LANE_{CNTL,STATUS}`: per-lane PCIe margining fields for lanes 3-15, with receiver number, margin type, usage model, and payload fields.
- `BIFPLR3_PCIE_CCIX_*`: CCIX capability/header/control/status fields, including ESM support, supported data rates, calibration status/control, optimized TLP format support, and per-lane 20GT/25GT ESM equalization presets.
- `BIFPLR4_*`: start of `addressBlock: nbio_pcie0_bifplr4_cfgdecp`, covering PCI/PCIe config-space style fields for a bridge/root-port-like function: vendor/device IDs, command/status, class codes, bus numbers, memory/io windows, interrupt controls, PM capability, PCIe capability, MSI, SSID, MSI map, VSEC, VC resources, device serial number, AER, ACS, multicast, L1 PM substates, DPC, RP PIO logs, ESM, DLF, and 16GT PHY capability fields.
- Repeated lane families include `BIFPLR4_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, and `BIFPLR4_LANE_*_EQUALIZATION_CNTL_16GT` beginning near the chunk end.

Dependencies are purely preprocessor-level: this header exposes constants and depends on consumers to include it alongside matching register offset headers and register access helpers. No functions, structs, includes, or runtime logic are visible in this chunk.

Integration role: these masks/shifts are ABI- and hardware-contract relevant. AMDGPU NBIO/PCIe setup, link training, error handling, power management, and diagnostic paths can use these names to access exact hardware bit layouts for NBIO PCIe register blocks. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which likely aligns with AMD register access macros elsewhere.

Risks:

- Any incorrect mask/shift silently writes or reads the wrong hardware field.
- Large repeated lane definitions are prone to generation or copy/paste inconsistencies; visible repeated patterns should stay mechanically consistent across lanes and speeds.
- Many status/error registers may be write-1-to-clear or otherwise side-effectful in hardware, but this header does not encode access semantics.
- Mask constants use `L` suffix and fixed-width-looking values; consumers must still use appropriately sized integer types.

Study notes:

- Treat this file as hardware metadata, not business logic.
- Compare related fields by register family: `*_STATUS`, `*_MASK`, and `*_SEVERITY` often share identical bit positions but different semantics.
- For PCIe work, focus on the capability groups: Link, Device, AER, ACS, DPC, L1 PM, ESM, and lane equalization.
- For debugging link issues, the most relevant visible fields are link speed/width/status, lane error status, equalization phase status, and per-lane preset controls.
