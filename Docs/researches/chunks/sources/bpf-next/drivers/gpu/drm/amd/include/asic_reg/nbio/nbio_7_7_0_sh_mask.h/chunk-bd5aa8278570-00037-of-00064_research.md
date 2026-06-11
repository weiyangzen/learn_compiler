## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style C header fragment defining bit shifts and masks for AMD NBIO 7.7.0 PCIe/BIF register fields. It contains no functions or data objects, only preprocessor constants following the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important visible register groups include:

- `BIFPLR0_1_*`: PCIe root-port PIO exception logging, ESM capabilities/control/status, Data Link Feature capability/status, 16GT/32GT link capability/control/status, per-lane equalization, PCIe margining, and CCIX/ESM controls.
- `BIFPLR1_1_*`: begins a new `addressBlock: nbio_pcie1_bifplr1_cfgdecp`, defining standard PCI/PCIe configuration-space fields: vendor/device IDs, command/status, bridge bus windows, PM capability, PCIe capability, MSI, SSID, VSEC, VC, serial number, AER, secondary PCIe capability, ACS, and multicast capability.

The symbols encode hardware ABI details: exact bit positions and masks for MMIO/config-space register access. Driver code likely combines these constants with register address definitions from companion headers to read, mask, shift, and update hardware fields. Examples visible here include error-reporting controls (`PCIE_UNCORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ROOT_ERR_STATUS`), link training/equalization state (`LINK_STATUS_16GT`, `LINK_STATUS_32GT`, `PCIE_LANE_*_EQUALIZATION_CNTL`), and security/isolation controls (`PCIE_ACS_CAP`, `PCIE_ACS_CNTL`).

Dependencies are purely preprocessor-level: consumers need C compilation and the companion address/offset header for actual register locations. The constants use `L`-suffixed integer literals, so callers should be careful about signedness and width when mixing with `u32`, `uint32_t`, or wider register values.

Integration role: this header is a low-level contract between AMDGPU/NBIO driver logic and the ASIC register layout. It enables shared register access helpers to avoid hard-coded numeric bit fields. The repeated lane macros for lanes 0-15 suggest consumers may either use explicit per-lane register symbols or generate/register-select through address tables elsewhere.

Risks and pitfalls:

- The file is likely machine-generated; manual edits risk diverging from hardware specifications.
- Adjacent fields have similar names across `BIFPLR0_1` and `BIFPLR1_1`; using the wrong prefix could target the wrong port/address block.
- Some fields named `RESERVED` expose full masks; writing those without hardware guidance could be unsafe.
- Several status fields represent write-one-to-clear or hardware-owned semantics in PCIe-style registers, but this chunk does not state access type, so consumers must verify behavior elsewhere.
- The chunk starts and ends mid-file, so include guards, address definitions, and later `PCIE_MC_*` fields are not visible here.

Study notes: read this file as a register-field dictionary, not algorithmic code. For any driver change, trace from the access site to the exact `BIFPLR*_1_*` register prefix, confirm the field mask/shift width, and check whether the matching register address comes from the same NBIO version and address block.
