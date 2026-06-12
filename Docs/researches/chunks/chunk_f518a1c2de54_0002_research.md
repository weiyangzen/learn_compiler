# Chunk Research: chunk_f518a1c2de54_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 2456-4914

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains only preprocessor constants: field `__SHIFT` values and field `_MASK` values grouped by register-name comments. There are no C functions, structs, enums, includes, or executable statements in this range.

The requested range starts inside `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY` and ends inside the `BIF_CFG_DEV0_EPF0_PCIE_LANE_*_EQUALIZATION_CNTL` series. Complete interpretation of both boundary regions needs adjacent chunks.

## APIs and Definitions

The public API is the macro namespace exported to AMDGPU/DRM code for extracting, testing, and composing NBIO PCI/PCIe configuration register fields. The visible pattern is:

- `BIF_CFG_*__FIELD__SHIFT` gives the right-shift amount for a register field.
- `BIF_CFG_*__FIELD_MASK` gives the already-positioned bit mask for that field.
- Register comments such as `//BIF_CFG_DEV2_RC_LINK_CAP` group the macros by PCI configuration register.
- Address-block comments identify generated hardware decode groups, notably `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.

Major visible macro families:

- Tail of `BIF_CFG_DEV1_RC`: PCIe Advanced Error Reporting, corrected-error status/masks, AER capability control, header/TLP prefix logs, root error command/status/source ID, secondary enhanced capability, lane error status, 8 GT/s per-lane equalization controls for lanes 0-15, ACS capability/control, Data Link Feature capability/status, PCIe 16 GT/s PHY capability/status/equalization fields, and PCIe margining port/lane control/status fields for lanes 0-15.
- Full `BIF_CFG_DEV2_RC` address block: root-complex PCI bridge identity/class/header/BIST fields, BARs, bus numbering, I/O and memory window fields, bridge status/control, power-management status/control, PCIe capability/device/link/slot fields, MSI and SSID/MSI-map fields, vendor-specific enhanced capability fields, virtual-channel capability/resource fields, serial-number fields, corrected-error AER fields, TLP/header logs, secondary enhanced capability, lane error status, ACS capability/control, and short 16 GT/s PHY/margining enhanced capability headers.
- Start and middle of `BIF_CFG_DEV0_EPF0`: endpoint function 0 identity/class/header/BIST fields, BAR1-BAR6 and ROM/CIS/subsystem fields, interrupt/min-grant/max-latency fields, vendor capability and adapter ID aliases, PMI capability/status/control fields, PCIe capability/device/link fields, MSI and MSI-X fields, vendor-specific and virtual-channel enhanced capability fields, serial-number fields, complete uncorrectable/correctable AER status/mask/severity/control fields, header/TLP prefix logs, resizable BAR capability/control fields for BAR1-BAR6, power-budgeting fields, Dynamic Power Allocation fields and substate allocation fields, secondary enhanced capability, Link Control 3, lane error status, and per-lane 8 GT/s equalization controls through lane 13.

This slice contains 2134 `#define` lines: 1064 shift macros and 1070 mask macros. The imbalance is visible because the line range cuts through two generated register groups.

## Control Flow

There is no runtime control flow in this chunk. Consumers elsewhere select these macros at compile time and use them with register reads/writes or bitfield helpers.

The only ordering visible here is hardware-layout ordering: PCI/PCIe capability structures, enhanced capability lists, repeated per-lane tables, and repeated root-complex or endpoint-function blocks. That ordering may matter to generator validation or human comparison against PCI configuration-space layouts, but the C preprocessor does not enforce sequencing.

## State

The chunk represents static hardware bitfield metadata:

- Shift constants are small bit positions such as `0x0`, `0x4`, `0x10`, or `0x1f`.
- Mask constants are positioned integer masks with an `L` suffix, including 8-bit, 16-bit, 32-bit, and high-bit fields such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`.
- Repeated lane/equalization and lane/margining registers expose homogeneous state across lanes; each lane has the same field layout under a lane-specific macro name.
- Several register groups represent writable control state, including command bits, power-management controls, PCIe link/device controls, MSI/MSI-X control, ACS control, AER masks/severities, resizable BAR controls, DPA controls, and lane equalization/margining controls.
- Other groups represent status or captured diagnostic state, including PCI status, link/device/slot status, corrected/uncorrected error status, header/TLP prefix logs, lane error status, VC negotiation status, DPA status, and margining status.

The header does not encode reset values, write-one-to-clear semantics, read-only/write-only policy, lock ordering, or whether a field is valid on a given product configuration.

## Dependencies

This file depends on the generated AMD register naming contract used by the AMDGPU driver:

- Callers need the matching NBIO 7.7.0 offset/address header to locate the registers; this chunk only supplies field positions and masks.
- Callers need register access helpers elsewhere to read or write PCI configuration/MMIO-backed NBIO registers and apply these masks safely.
- Field names mirror PCI/PCIe concepts, so semantic interpretation depends on PCI/PCI Express specifications and AMD hardware documentation.
- The repeated `DEV1_RC`, `DEV2_RC`, and `DEV0_EPF0` namespaces imply corresponding address blocks and register offset definitions outside this chunk.

## Risks

- Manual edits are high risk. A wrong shift or mask can silently corrupt PCIe configuration, error reporting, MSI/MSI-X programming, ACS isolation, BAR sizing, power management, or link equalization behavior.
- The generated naming has intentional-looking repetition. Mechanical deduplication across `DEV1_RC`, `DEV2_RC`, and `DEV0_EPF0` would break source compatibility and may erase device/function-specific differences.
- Register names ending in `_MASK` produce field macros ending in `_MASK_MASK`, for example corrected-error mask fields. This is awkward but intentional in the generator pattern; cleanup would likely break users.
- Some fields use full-width masks or high-bit masks with signed-looking `L` constants. Consumers must use appropriate unsigned types when combining or inverting masks.
- Per-lane tables are easy to damage with copy/paste mistakes. This chunk includes complete DEV1 lane 0-15 tables and a partial DEV0 EPF0 lane table; validation should compare against the authoritative generated register database.
- AER status/mask/severity fields have similar names but different semantics. Mixing status, mask, and severity macros in callers would compile but change error handling behavior.

## Unresolved Cross-Chunk References

- Prior chunk: beginning of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY`, including its comment header and earlier severity fields before line 2456.
- Prior chunk: earlier `BIF_CFG_DEV1_RC` PCI/PCIe capability fields that define the start of this root-complex block.
- Next chunk: remainder of `BIF_CFG_DEV0_EPF0_PCIE_LANE_13_EQUALIZATION_CNTL`, lane 14-15 equalization controls, and following DEV0 EPF0 enhanced capability fields.
- External offset header: register address macros for the `BIF_CFG_*` names described here.
- External driver users: the actual read/modify/write paths, error interrupt handling, PCIe link management, BAR sizing, ACS policy, MSI/MSI-X setup, and power-management flows are not visible in this macro-only chunk.
