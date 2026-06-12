# Chunk Research: chunk_554a91db7ef5_0060

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 142645-145094

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register shift/mask header slice. It contains only C preprocessor `#define` constants plus register/address-block comments. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable statements.

Within the requested 2,450 lines, there are 2,134 visible `#define` lines and 310 visible `//` comment lines. The range starts inside `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS`, covers the remainder of the visible EPF2 PCIe advanced capability definitions, all visible `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, nearly all visible `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, and ends inside `BIF_CFG_DEV0_EPF5_1_COMMAND`.

Major register families visible in this chunk include:

- EPF2 PCIe AER fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, TLP prefix logs, resizable BAR capability/control, power budget, DPA, ACS, PASID, and ARI fields.
- Complete EPF3 PCI configuration-space style fields: vendor/device IDs, command/status, class/revision/header/BIST, base address registers, ROM/capability/interrupt fields, vendor and adapter capabilities, power management, PCIe capability/link/device controls, MSI/MSI-X, SATA capability/index/data, vendor-specific PCIe capability, AER, BAR, power budget, DPA, ACS, PASID, and ARI fields.
- EPF4 repeats the same broad field set as EPF3 through `PCIE_ARI_CNTL`.
- EPF5 begins at the final boundary with vendor ID, device ID, and the first six `COMMAND` shift definitions.

## APIs

The API surface is a collection of preprocessor symbols used by register access code. Each symbol encodes the endpoint function, register, field, and constant kind:

- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>__SHIFT` gives the starting bit offset.
- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_MASK` gives the bit mask, usually with an `L` suffix.
- Register comments such as `//BIF_CFG_DEV0_EPF4_1_PCIE_ACS_CAP` delimit generated field groups.
- Address-block comments identify endpoint-function blocks, for example `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, `...epf4...`, and `...epf5...`.

The constants describe PCI/PCIe configuration fields rather than callable APIs. Representative fields include command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), status bits (`INT_STATUS`, `CAP_LIST`, error status flags), PCIe device/link capability and control fields, MSI/MSI-X table fields, AER error classification fields, full-width header/prefix log dwords, BAR sizing/index fields, and virtualization/isolation capabilities such as ACS, PASID, and ARI.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors a generated register database:

1. Finish EPF2 advanced PCIe error and extended capability field definitions.
2. Enter the EPF3 address block and define standard PCI configuration header fields.
3. Continue EPF3 through PM, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power, DPA, ACS, PASID, and ARI extended capabilities.
4. Repeat the same pattern for EPF4.
5. Start EPF5 and stop partway through its `COMMAND` register.

Consumer control flow lives outside this header. Typical driver code includes this mask header with `nbio_7_7_0_offset.h`, reads or writes a register through AMDGPU MMIO/config helpers, and uses these masks/shifts to encode or decode packed bitfields.

## State

The chunk stores no software state. It defines constants that describe hardware register state in NBIO PCIe endpoint-function configuration spaces.

Visible state categories include:

- PCI command/status state: I/O, memory, bus mastering, parity/SERR, fast back-to-back, interrupt-disable, capability-list, target/master abort, and parity/system-error indication fields.
- Device identity and layout state: vendor/device IDs, revision/class code, cache line, latency, header type, BIST, BARs, ROM BAR, capability pointers, subsystem/adapter IDs, and interrupt line/pin fields.
- PCIe capability state: device/link capabilities, device/link controls, device/link status, second-generation capability/control/status fields, completion timeout, atomic operations, OBFF, LTR, EETLPP, TPH, lane/speed/width indicators, and equalization-related status.
- Interrupt state: MSI and MSI-X capability lists, message control, message address/data, mask/pending fields, table and PBA BIR/offset fields.
- Error-reporting state: AER uncorrectable and correctable error status/mask/severity, ECRC generation/check controls, first-error pointer, header logs, and TLP prefix logs.
- Resource and power-management state: resizable BAR capability/control for BAR1 through BAR6, power budget data selection/data/capability, and DPA substate/latency/power-allocation fields.
- Isolation and address-translation state: ACS capability/control, PASID capability/control, and ARI capability/control fields.

Most fields are paired shift/mask definitions. Full-width log/data fields use `0xFFFFFFFFL`, 16-bit fields use masks such as `0xFFFFL`, and compact PCIe capability fields use narrow masks such as `0x0001L`, `0x0070L`, `0xFF00L`, or `0xFFF00000L`.

## Dependencies

- The matching address definitions are outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; this chunk provides field layout only.
- Direct tree usage is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio_7_7_0_offset.h` and `nbio_7_7_0_sh_mask.h`.
- Register access depends on AMDGPU NBIO/MMIO helper code outside this header. Those consumers are responsible for combining masks, shifts, register offsets, and instance/base selection correctly.
- Semantic details such as reset values, read/write permissions, write-one-to-clear behavior, side effects, and hardware sequencing are not encoded here; they come from the ASIC register database/specification and driver usage.
- EPF2, EPF3, EPF4, and EPF5 names imply endpoint-function-specific register layouts. Correct use depends on matching each mask/shift prefix with the corresponding endpoint-function register address prefix.

## Risks

- Numeric fidelity is the central invariant. A wrong shift or mask silently targets the wrong hardware bits while still compiling.
- The repeated EPF3 and EPF4 patterns are highly copy/paste-like. Consumer code can accidentally combine an EPF3 mask with an EPF4 address, or an EPF2/EPF5 boundary symbol with the wrong function, without compiler type protection.
- This chunk includes fields with control side effects by naming, including command enables, bus mastering, MSI/MSI-X enables and masks, AER masks/severity bits, ECRC controls, ACS/PASID/ARI enables, DPA controls, and BAR size/index controls. The header does not express safe update order or read-modify-write requirements.
- Error status fields and header/TLP logs likely have hardware-specific latch/clear semantics. The shift/mask constants alone do not reveal whether bits are read-only, write-one-to-clear, sticky, or destructive-on-read.
- Reserved or omitted bit ranges are implicit when no field macro is present. Whole-register writes using only visible fields must preserve unknown bits unless surrounding driver code or hardware documentation states otherwise.
- The chunk starts and ends mid-register group, so local completeness checks can falsely report missing shift/mask pairs at both boundaries.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF2_1_PCIE_UNCORR_ERR_STATUS` begins before line 142645. This chunk starts at `DLP_ERR_STATUS__SHIFT`; any register comment and earlier fields are in the previous chunk.
- Earlier EPF2 definitions, including the standard PCI header, PCIe capability, MSI/MSI-X, SATA/vendor-specific capability, and the beginning of AER, are outside this line range.
- EPF5 continues after line 145094. This chunk only includes vendor ID, device ID, and `COMMAND` shifts through `PAL_SNOOP_EN__SHIFT`; the remaining `COMMAND` shifts, all `COMMAND` masks, and later EPF5 register groups are in the next chunk.
- Address offsets, register base indexes, endpoint-function instance mapping, reset values, and access permissions require the offset header and/or external register documentation.
- A per-file merged report should reconcile this chunk with adjacent chunks to confirm complete EPF2/EPF5 boundary registers and to determine whether EPF3 and EPF4 are exact generated replicas or have any endpoint-specific differences outside the visible range.
