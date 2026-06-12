# Chunk Research: chunk_77eaa840c3de_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 7457-9899

## Scope

This chunk is a generated NBIO 7.9.0 ASIC register field-mask header slice. It exports C preprocessor macros only: `__SHIFT` bit offsets and `_MASK` masks for PCI/PCIe configuration-space fields. There are no functions, structs, branches, loops, locks, or direct MMIO/config-space accesses in this range.

The range starts at the root-complex `BIF_CFG_DEV0_RC0_MSI_MSG_DATA` fields and continues through RC0 PCIe capabilities, AER, equalization, margining, and 32GT link fields. At line 8501 it switches address blocks to `aid_nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, then covers endpoint function `BIF_CFG_DEV0_EPF0_0` base PCI config fields, PCIe/PMI/MSI/MSI-X capabilities, AER, BAR, power, DPA, ACS, ATS, PRI, PASID, multicast, LTR, ARI, and SR-IOV fields. The chunk ends at the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` register comment; its shift/mask definitions are outside the requested line range.

## Exported APIs and Macro Families

- RC0 MSI and subsystem/vendor fields expose MSI data variants, SSID capability list fields, subsystem vendor ID, and subsystem ID.
- RC0 vendor-specific and virtual-channel macros define enhanced capability list headers, VSEC header/length/revision, scratch registers, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields.
- RC0 device serial number and AER macros cover serial-number low/high dwords, uncorrectable/correctable error status, masks, severity, ECRC controls, header/TLP-prefix logs, root error command/status, and error source IDs.
- RC0 secondary PCIe, link equalization, data-link feature, 16GT PHY, margining, and 32GT link macros describe link control/status, lane error status, per-lane equalization controls for lanes 0-15, 16GT lane controls, lane margining control/status for lanes 0-15, and 32GT link capability/control/status.
- EPF0 base PCI configuration macros expose vendor/device IDs, command/status bits, revision/class/header/BIST fields, BARs 1-6, CardBus CIS pointer, subsystem adapter IDs, ROM BAR fields, capability pointer, interrupt line/pin, latency/grant, and a vendor capability header.
- EPF0 PMI and PCIe base capability macros cover power-management capabilities/status/control, PCIe capability header, device capability/control/status, link capability/control/status, PCIe capability 2 controls/status, and link capability/control/status 2.
- EPF0 interrupt capability macros cover MSI, MSI-X, message address/data, extended data, mask/pending bitmaps, MSI-X table, and PBA BIR/offset fields.
- EPF0 extended capability groups repeat several RC0 concepts for endpoint context: vendor-specific VSEC, virtual channels, device serial number, AER, TLP prefix logs, secondary/link equalization, ACS, and per-lane equalization controls.
- EPF0 BAR, power, and DPA macros cover BAR1-BAR6 aperture/control-style fields, power budgeting data selection/data/capability, dynamic power allocation capabilities, latency indicator, current/controlled substate, and substate power allocations 0-7.
- EPF0 ATS/PRI/PASID/multicast/LTR/ARI/SR-IOV macros describe address translation services, page request interface, PASID capabilities and enables, multicast group/address/blocking registers, latency tolerance reporting, alternative routing-ID interpretation, and SR-IOV VF enable/count/stride/function dependency fields.

## Control Flow and Programming Model

This header has no executable control flow. The visible programming model is implicit in the register-field naming:

- Capability-list fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`, and legacy `NEXT_PTR`) describe linked PCI/PCIe capability discovery state. Driver code elsewhere combines these masks with companion offset macros to parse or program capability space.
- Control/status pairs define the standard read-modify-write and poll/readback flow: enable a feature in `*_CNTL` or `*_CONTROL`, observe negotiated or latched state in `*_STATUS`, and preserve unrelated bits via the generated masks.
- Error-reporting registers expose AER handling flow: uncorrectable/correctable status bits are masked or classified by companion mask/severity fields, root reporting is enabled with root error command bits, and captured headers/source IDs are read from log registers.
- Link management fields imply sequences for PCIe training and equalization: set target speed or equalization controls, request retraining/equalization, observe link-training/status/equalization-complete bits, and inspect lane error or per-lane preset state.
- Interrupt configuration follows PCI MSI/MSI-X programming structure: capability/control fields gate MSI/MSI-X operation, address/data fields hold message routing, and mask/pending/table/PBA fields represent per-vector state.
- Virtualization and IOMMU-facing features are staged by capability and enable fields: ACS, ATS, PRI, PASID, ARI, and SR-IOV expose supported capabilities plus explicit control bits for enabling translation, page requests, PASID permissions, ARI grouping, VF memory-space enable, and VF counts.

## State Represented

The macros represent hardware/configuration-space bit layouts rather than software-owned state. Visible state categories include:

- Root-complex PCIe configuration state for MSI data, SSID, vendor-specific capabilities, virtual-channel arbitration/resource mapping, serial number, AER, root error reporting, secondary PCIe link/equalization, data-link feature status, 16GT and 32GT link operation, and per-lane margin/equalization state.
- Endpoint identity and enumeration state for vendor/device IDs, class/revision, command/status, BARs, ROM BAR validation/details, capability pointers, interrupt routing pins/lines, and subsystem IDs.
- Endpoint power-management state for PMI power state/PME/data fields, PCIe ASPM/link power controls, power budgeting records, dynamic power allocation substates, and LTR latency values.
- Endpoint PCIe transaction-control state for maximum payload/read request size, relaxed ordering, no-snoop, extended tags, completion timeout, atomic operations, ID-based ordering, ten-bit tags, end-to-end TLP prefixes, FLR initiation, and emergency power-reduction indicators.
- Interrupt state for MSI/MSI-X enablement, multi-message controls, 64-bit and extended-message data support, vector masks, pending bits, MSI-X table offset/BIR, and PBA offset/BIR.
- Error state for correctable/uncorrectable AER conditions including DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, atomic/TLP-prefix blocking, replay/link-layer errors, and header-log overflow.
- PCIe fabric/security/translation state for ACS source validation, translation blocking, P2P redirect controls, egress control/vector fields, ATS invalidation and ATC enable, PRI enable/reset/status/capacity/allocation, PASID width and permission controls, multicast windows and blocking masks, and ARI function grouping.
- SR-IOV state for VF migration capability/status, VF enable, VF memory-space enable, ARI hierarchy behavior, ten-bit tag requester support/enable, initial/total/current VF counts, function dependency link, first VF offset, and VF stride.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register naming convention. It is meant to be consumed with companion NBIO 7.9.0 register offset/base-index headers that provide the actual config-space or MMIO addresses for each `BIF_CFG_DEV0_RC0_*` and `BIF_CFG_DEV0_EPF0_0_*` register.

Consumers are AMDGPU/NBIO and PCIe-related register-access helpers that compose values using a register address, field mask, and shift. The field macros do not define enumerated values, reset defaults, access permissions, write-one-to-clear behavior, locking, ordering constraints, or the firmware/PCI-core ownership boundaries for each register.

## Risks

- The chunk begins after the RC0 MSI capability header/control/address fields. A reader using only this chunk would miss the start of the RC0 MSI programming context.
- The address block changes at line 8501 from RC0/root-complex-style names to EPF0 endpoint-function names. Generated documentation or code should not merge these namespaces as one register bank.
- The chunk ends on the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` comment without the associated `__SHIFT` and `_MASK` macros, so that register is only a cross-chunk boundary marker here.
- Many fields are PCIe capability, control, status, mask, severity, or clear/ack fields. The macros alone do not identify side effects such as write-one-to-clear status bits, sticky error latches, FLR-triggering bits, retrain/equalization triggers, or SR-IOV enable sequencing.
- Several repeated per-lane/per-capability layouts invite copy/paste drift. RC0 and EPF0 AER/VC/equalization fields look structurally similar but belong to different functions and should be validated against the companion offsets before reuse.
- Incorrect shifts or masks in this generated header can corrupt neighboring configuration bits, potentially breaking PCI enumeration, link training, error reporting, MSI/MSI-X delivery, ATS/PRI/PASID operation, or SR-IOV VF exposure.
- Full-width masks such as BARs, header logs, multicast masks, PRI capacities, and MSI pending/mask registers still require semantic interpretation from PCIe specs and surrounding driver code; field width does not imply legal values or safe write patterns.

## Unresolved Cross-Chunk References

- Lines before 7457 contain the beginning of the RC0 MSI capability block, including the capability list, message control, and message address fields needed for a complete RC0 MSI description.
- Earlier chunks likely define the RC0 PCIe device/link base capability fields preceding MSI, which are needed to understand the full RC0 root-complex configuration-space layout.
- Lines after 9899 define `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` shift/mask fields and continue the SR-IOV capability with supported/system page size, VF BARs, migration-state array offset, and following endpoint extended capabilities.
- Companion `nbio_7_9_0_offset.h` or equivalent generated address headers are required to bind these field masks to actual registers and to distinguish address spaces and instances.
- Driver sources outside this header are required to resolve feature ownership and sequencing, including PCI core versus AMDGPU writes, SR-IOV VF creation order, ATS/PRI/PASID interaction with IOMMU code, AER status clear semantics, and link retraining/equalization policy.
