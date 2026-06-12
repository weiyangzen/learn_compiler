# Chunk Research: chunk_615d19c06f88_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` lines 21963-24411.

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains C preprocessor constants only, with 2,100 `#define` entries in this line range. There are no functions, structs, storage objects, includes, conditionals, or executable statements.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` mask list, continues through late PCIe extended-capability masks for device 0 endpoint function 0, covers the full visible GPU IOV vendor-specific capability block for EPF0, then switches at line 23524 to the `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block and documents EPF1 PCI config-space masks through the first fields of `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`.

## API Surface

The public API is a flat macro namespace used by AMDGPU/NBIO code to encode and decode hardware register fields:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` or `<REGISTER>__<FIELD>__MASK` gives the corresponding bit mask. This file uses the generated double-underscore field convention, for example `BIF_CFG_DEV0_EPF1_COMMAND__BUS_MASTER_EN_MASK`.

Major EPF0 register families in this chunk:

- PCIe Dynamic Power Allocation: tail of `PCIE_DPA_CAP`, latency indicator, DPA status/control, and eight substate power allocation registers.
- PCIe secondary and lane equalization: secondary enhanced capability list, link control 3, lane error status, and Gen3 per-lane equalization control for lanes 0-15.
- PCIe access/translation capabilities: ACS enhanced cap/cap/control, ATS enhanced cap/cap/control, Page Request Interface control/status/capacity/allocation, PASID enhanced cap/cap/control, and multicast capability/control/address/block registers.
- PCIe link/power/virtualization capabilities: LTR, ARI, SR-IOV capability/control/status, initial/total/current VFs, VF offset/stride/device ID, page size, VF BAR base addresses, and VF migration state array offset.
- Requester and link feature capabilities: TPH requester capability/control, data link feature capability/status, 16 GT/s PHY capability list, 16 GT/s link cap/control/status, 16 GT/s parity mismatch status, and per-lane 16 GT/s equalization controls.
- PCIe lane margining: margining capability/status and lane 0-15 margining control/status masks.
- VF resizable BAR capability: VF resize BAR enhanced capability list and BAR1-BAR6 capability/control masks.
- AMD GPU IOV vendor-specific capability: GPUIOV enhanced-cap list and VSEC header, SR-IOV shadow, interrupt enable/status, soft PF FLR, HVVM mailbox DW0-DW2, context location/offset, total framebuffer accounting, per-engine schedule offsets, region selection, P2P over XGMI enable, VF0-VF30 framebuffer size/offset registers, and UVD/VCE/GFX/UVD1 scheduling data words.

Major EPF1 register families in this chunk:

- Standard PCI config fields: vendor/device ID, command/status, revision/class code, cache line, latency, header/BIST, BAR1-BAR6, CIS pointer, subsystem/adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power management: vendor cap list, PMI cap list, PM capability, and PM status/control.
- PCIe base capability: PCIe cap list/cap, device cap/control/status, link cap/control/status, device cap2/control2/status2, link cap2/control2/status2.
- Interrupt capabilities: MSI cap/message control/address/data/mask/pending fields and MSI-X cap/message control/table/PBA fields.
- EPF1 vendor-specific and virtual channel capabilities: VSEC enhanced capability/header payload placeholders, VC enhanced-cap list, port VC caps/control/status, and VC0/VC1 resource caps/control/status.
- Device serial number and AER: serial-number enhanced capability and DW1/DW2, advanced error reporting enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- EPF1 BAR and power budget capabilities: BAR enhanced capability list, BAR1-BAR6 size support/control, power budget enhanced capability list, data selector, and the beginning of power budget data fields.

## Control Flow

There is no local control flow. Downstream control flow is created by C code that includes this header and combines these constants with register offsets and MMIO/config-space access helpers.

Typical use patterns implied by the constants are:

- Encode writes with `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD__MASK`.
- Decode reads with `(reg & REGISTER__FIELD__MASK) >> REGISTER__FIELD__SHIFT`.
- Poll status fields such as DPA substate status, PCIe lane/link equalization status, page request response/status bits, SR-IOV VF state, GPUIOV mailbox valid/ack bits, MSI/MSI-X pending or mask bits, VC negotiation status, and AER status fields.
- Change hardware behavior by writing control fields such as DPA substate control, ACS/ATS/PASID/PRI/ARI/SR-IOV enables, link retrain/disable/speed/equalization controls, margining lane commands, VF resizable BAR sizing, GPUIOV interrupt enables, soft PF FLR, power-management state/control bits, MSI/MSI-X enables, VC controls, and AER masks/severity settings.

## State Represented

The macros describe hardware-visible state, not C memory state:

- PCIe endpoint identity and config state for EPF1, including IDs, class code, command/status, BARs, ROM BAR, subsystem IDs, interrupts, and capability pointers.
- PCIe capability state for both the late EPF0 capability area and the beginning/middle of EPF1: power management, device/link capabilities, link status, MSI/MSI-X, virtual channels, AER, BAR sizing, and power budget data.
- Advanced PCIe protocol features: DPA, ACS, ATS, PRI/page requests, PASID, multicast, LTR, ARI, SR-IOV, TPH, data link features, 16 GT/s equalization, lane margining, and resizable BAR support.
- Virtualization and GPU IOV state: SR-IOV VF counts/stride/BARs/page size, GPUIOV VSEC identity, VF enable and selected VF number shadow, PF/VF mailbox state, GPUIOV interrupt enable/status bits for GFX/UVD/UVD1/VCE and HVVM mailbox events, soft PF FLR, per-VF framebuffer allocation, total framebuffer accounting, schedule-table offsets, and P2P-over-XGMI enable bits.
- Error and reliability state: PCI legacy status errors, PCIe device errors, AER uncorrectable/correctable status/mask/severity fields, AER header/TLP prefix logs, 16 GT/s parity mismatch status, and lane error status.

## Dependencies

This chunk is usable only together with the rest of the generated AMD register interface:

- Matching register address macros are expected in companion NBIO 2.3 offset/address headers. This chunk provides bit positions and masks only.
- Earlier and later lines of `nbio_2_3_sh_mask.h` provide adjacent registers and chunk-boundary-completed definitions.
- Driver code must provide the MMIO/config-space read-modify-write helpers and any wrapper macros that pair offsets with these field constants.
- Hardware semantics depend on the NBIO/PCIe/IP specifications. The macro names identify fields but do not encode reset values, access permissions, write-one-to-clear behavior, read side effects, or sequencing requirements.

## Risks

- The line range is boundary-sensitive. It starts after the first two `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` mask lines and therefore only includes the last three masks for that register; the full shift list and earlier masks are in the previous chunk.
- The range ends in the middle of `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`. It includes all six shift macros and only the `BASE_POWER_MASK`; the remaining masks, `PCIE_PWR_BUDGET_CAP`, and later EPF1 DPA fields continue after line 24411.
- These generated macros are global, untyped C preprocessor symbols. Misselecting an EPF0 macro for EPF1, or vice versa, can silently encode the wrong hardware register field if offsets are also wrong.
- Many fields control safety-sensitive PCIe behavior. Incorrect masks or shifts around bus mastering, memory access, link retrain/disable, SR-IOV VF BARs, soft PF FLR, MSI/MSI-X masking, AER severity/mask, ATS/PASID/PRI, ACS, ARI, DPA, VC allocation, or lane margining can lead to device hangs, bad DMA exposure, lost interrupts, incorrect error reporting, or malformed PCIe capability advertisement.
- Status and log fields may have side effects that are not documented here. Names such as `*_STATUS`, `*_PENDING`, `*_HDR_LOG*`, `*_TLP_PREFIX_LOG*`, mailbox valid/ack fields, and AER error bits need external access semantics before read/modify/write use.
- Repeated lane and VF register patterns are easy to handle incorrectly with hand-written loops because lanes 0-15, VFs 0-30, mailbox DW1/DW2, and BAR1-BAR6 each use different macro names rather than indexed constants.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP`, including its shift macros and the `SUBSTATE_MAX`/`TRANS_LAT_UNIT` masks, plus earlier EPF0 power-budget capability fields.
- Previous EPF0 context: this chunk is late in the `bif_cfg_dev0_epf0_bifcfgdecp` register block, so earlier EPF0 standard PCI config, PM, PCIe base, MSI/MSI-X, VC, AER, BAR, and power-budget fields are outside this range.
- Next chunk: continues `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA` masks after `BASE_POWER_MASK`, then likely adds EPF1 power budget cap, DPA capability fields, and later EPF1 extended capabilities.
- Companion offset/default headers: register offsets, base instances, reset values, field access types, and register-level side effects must be correlated outside this chunk before using these constants to modify driver behavior.
