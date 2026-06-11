## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.7.0 PCIe/BIF port configuration. It contains `#define` constants for register field shifts and masks, primarily for `BIFPLR4_3` tail fields and a large `BIFPLR5_1` address block labeled `nbio_pcie1_bifplr5_cfgdecp`.

Important symbols are all preprocessor macros following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible `BIFPLR5_1` block models PCI/PCIe configuration space fields: vendor/device IDs, command/status, class/revision/header/BIST, bus numbering, I/O and memory base/limit windows, ROM base, interrupt line/pin, capability-list headers, PM capability, PCIe capability, MSI, SSID, MSI mapping, vendor-specific enhanced capability, VC resources, serial number, AER, ACS, multicast, L1 PM substates, DPC, RP PIO logging, ESM, DLF, 16GT PHY, equalization, and lane margining. Repeated lane macros cover lanes 0-15 for equalization and lane margining, with identical field layouts per lane.

Dependencies are implicit C preprocessor consumers in the AMD DRM driver. This header itself has no functions, types, includes, or runtime logic in the visible chunk. It depends on external code knowing register addresses and using these masks/shifts to compose or decode MMIO/config-space register values.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants with register read/write helpers to safely isolate fields such as PCIe link speed/width, AER error bits, DPC trigger state, ACS controls, MSI configuration, L1 PM settings, and per-lane equalization/margining controls. The suffixes distinguish replicated PCIe root/bridge instances, so correctness of the prefix is as important as correctness of the field value.

Risks: values are magic hardware contract constants; a wrong mask or shift can silently program the wrong PCIe control bit. Many fields use overlapping names like `MASK_MASK` for mask-register fields, which is awkward but intentional in generated register headers. The chunk starts and ends mid-file, so include guards, register-address definitions, surrounding blocks, and final macro completion are not visible. Repetition across lanes increases copy-generation risk, but the visible lane blocks appear structurally consistent.

Study notes: read these macros as data, not behavior. For a field value, typical use is `(reg & FIELD_MASK) >> FIELD_SHIFT`; for writes, clear `FIELD_MASK`, then OR `(value << FIELD_SHIFT) & FIELD_MASK`. Pay attention to field width from the mask, especially for multi-bit controls such as payload size, link width, error severity, ACS controls, DPC trigger enable, ESM data-rate ranges, and lane margin payloads.
