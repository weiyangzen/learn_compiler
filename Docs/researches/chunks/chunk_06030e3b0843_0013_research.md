# Chunk Research: chunk_06030e3b0843_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 29354-31785

## Scope

This chunk is a generated AMD NBIO 2.3 register field-mask header slice. It exports C preprocessor macros only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers under `BIF_CFG_DEV0_EPF0_VF*`. There are no functions, structs, executable statements, branches, loops, locks, or direct MMIO/config-space reads in this range.

The slice starts in the middle of `BIF_CFG_DEV0_EPF0_VF1_COMMAND`, covering only the `INT_DIS` shift and all visible `COMMAND` masks, then continues through the rest of VF1's visible PCI/PCIe capability and extended capability macros. It fully covers the VF2 and VF3 BIF config blocks. It then covers VF4 from `VENDOR_ID` through the first four mask definitions of `LINK_CNTL2`, ending before the rest of `LINK_CNTL2` and the following VF4 `LINK_STATUS2` and extended capability registers.

## Exported APIs and Macro Families

- `BIF_CFG_DEV0_EPF0_VF1_*` macros in this range complete the tail of VF1 `COMMAND`, define VF1 `STATUS`, revision/class/header/BIST fields, BAR and ROM base address fields, subsystem adapter ID, capability pointer, interrupt line/pin/min/max latency fields, PCIe capability structure fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER fields, header/TLP prefix logs, ATS fields, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF2_*` macros cover a complete generated virtual-function block. The block starts at the `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` address-block marker and includes vendor/device IDs, command/status, class-code bytes, BIST/header/BARs, standard PCIe capability registers, MSI/MSI-X capability registers, vendor-specific capability registers, AER, ATS, and ARI.
- `BIF_CFG_DEV0_EPF0_VF3_*` macros mirror the VF2 block under the `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` address-block marker. The visible register families and bit layouts match the VF2 shape.
- `BIF_CFG_DEV0_EPF0_VF4_*` macros begin the VF4 block under the `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` marker. This chunk includes standard PCI config fields through PCIe link capability/control/status and device capability/control/status 2. The range ends partway through `LINK_CNTL2`, after `TARGET_LINK_SPEED`, compliance entry, autonomous speed disable, and selectable deemphasis masks.
- Common standard PCI fields include `COMMAND` bits for I/O, memory, bus mastering, special cycles, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits for interrupt status, capability list, parity/system errors, target/master aborts, and DEVSEL timing; and class/revision/header/BIST fields.
- Common PCIe capability fields include device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI and MSI-X structures, AER status/mask/severity/capability/log registers, ATS capability/control, and ARI capability/control.

## Control Flow and Programming Model

This header has no executable control flow. The visible programming model is the hardware field layout that driver code elsewhere uses with register access helpers and companion address headers.

- Standard PCI configuration flows are represented by fields such as `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`, `CAP_LIST`, BAR `BASE_ADDR`, subsystem IDs, interrupt line/pin, and capability-list `CAP_ID`/`NEXT_PTR` fields.
- PCIe device/link setup flows are represented by device capabilities, payload/read-request sizing, error-reporting enables, relaxed ordering/no-snoop controls, FLR initiation, link speed/width, ASPM/power-management controls, link retraining, bandwidth notification, and current link status.
- PCIe 2.0+ controls are represented by completion-timeout settings, ARI forwarding, atomic operation controls, ID-based ordering, LTR, OBFF, 10-bit tag requester support, end-to-end TLP prefix blocking, supported link speeds, SKP ordered-set support, and equalization/deemphasis controls.
- Interrupt programming is represented by MSI and MSI-X capability fields: enable bits, vector count fields, 64-bit address support, per-vector masking, MSI address/data/mask/pending registers, MSI-X table/PBA BAR indicators, table/PBA offsets, function mask, and MSI-X enable.
- Error handling is represented by AER fields: uncorrectable status/mask/severity bits, correctable status/mask bits, ECRC generation/check controls, first-error pointer, multi-header receive controls, header logs, and TLP prefix logs.
- IOMMU/virtualization-related PCIe capabilities are represented by ATS and ARI fields, including invalidate queue depth, page-aligned/global invalidate support, STU, ATC enable, ARI next-function number, ARI function-group capability, and ARI function-group enable/select bits.

## State Represented

The macros describe hardware-visible PCI/PCIe configuration state for NBIO/BIF virtual functions, not software-owned variables.

- Identity and enumeration state: vendor ID, device ID, revision ID, programming interface, subclass, base class, header type, and BIST capability/start/completion bits.
- Resource mapping state: BAR1-BAR6 base address fields, ROM base address, CardBus CIS pointer, adapter subsystem vendor/device IDs, capability pointer, interrupt line and pin, and latency/grant bytes.
- Command/status state: access enables, bus mastering, error-response enables, interrupt disable/status, capability-list presence, abort/system-error/parity status, and transaction pending state.
- PCIe device/link state: max payload support and size, max read request size, extended tag and phantom function settings, FLR capability/initiation, link speed/width, ASPM and clock power management controls, retraining status, data-link active status, slot clock, bandwidth-management/autonomous bandwidth interrupts, and DRS signaling bits.
- Extended device/link state: completion timeout support/value/disable, ARI, atomic operations, ID-based ordering, LTR, OBFF, 10-bit tags, TLP prefix support/blocking, emergency power reduction, FRS support, link speed support, SKP ordered-set support, RTM presence detect, crosslink, and deemphasis/compliance fields.
- MSI/MSI-X interrupt state: capability IDs/chaining pointers, MSI enable/multiple-message settings, MSI addresses/data/masks/pending bits, MSI-X table size, function mask, enable bit, table BIR/offset, and PBA BIR/offset.
- AER and diagnostic state: uncorrectable/correctable error status and masks, uncorrectable severity selection, ECRC capability/control, first-error pointer, TLP/header log registers, TLP prefix log registers, and vendor-specific scratch registers.
- ATS/ARI state: enhanced capability headers, ATS invalidate queue depth and ATC enable fields, ARI next-function/function-group capabilities, and ARI control fields.

## Dependencies and Consumers

This slice depends only on the C preprocessor and the AMD generated register-header naming convention. The macros are usable only when paired with companion register offset/base-index definitions for NBIO 2.3, because this file supplies field shifts and masks but not register addresses.

Expected consumers are AMDGPU NBIO/BIF/SR-IOV and PCIe configuration code that composes values, preserves unrelated bits, polls status, or decodes config-space fields using an address macro plus these `__SHIFT`/`_MASK` constants. The chunk itself does not define helper functions, value enums, reset defaults, access widths, write-one-to-clear behavior, locking requirements, or sequencing rules.

The repeated VF1-VF4 macro layout implies generated data shared across virtual functions of device 0 endpoint function 0. Cross-file consumers must select the correct VF instance namespace; the preprocessor will not prevent accidental use of the wrong `VF*` macro with a different register address.

## Risks

- The chunk begins at line 29354 inside `BIF_CFG_DEV0_EPF0_VF1_COMMAND`; the earlier `COMMAND` shift macros and the preceding VF1 vendor/device fields are outside this range. A merged report must not treat VF1 as complete from this chunk alone.
- The chunk ends at line 31785 inside `BIF_CFG_DEV0_EPF0_VF4_LINK_CNTL2`; the remaining `LINK_CNTL2` masks and subsequent VF4 `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions are outside this range.
- The generated naming pattern includes double `MASK` suffixes for fields whose hardware names already end in `MASK`, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers must distinguish the register name from the generated field-mask suffix.
- Many fields are write-sensitive hardware controls: BARs, bus mastering, memory access, interrupt enable/disable, FLR initiation, link retraining, completion timeout control, AER masks/severity, ATS enable, and ARI control. Incorrect read-modify-write masking can alter unrelated PCIe configuration bits.
- Error-status, mask, severity, and log registers share similar field names across multiple VF instances. Copy/paste or script-generated drift could route a VF2 operation through VF3/VF4 masks or vice versa without compile-time type checking.
- Multi-bit fields expose bit width only, not valid encodings or units. Payload size, read request size, ASPM, link speed, link width, completion timeout, OBFF, deemphasis, function group, and capability pointer values require PCIe spec and AMD hardware context.
- This header does not document access ordering or virtualization ownership. Some fields may be read-only, write-one-to-clear, hypervisor-controlled, or shadowed for SR-IOV virtual functions in ways not visible from masks alone.

## Unresolved Cross-Chunk References

- Lines before 29354 contain the beginning of VF1's block, including at least `DEVICE_ID` and the first `COMMAND` shift macros needed to describe VF1 completely.
- Lines after 31785 continue VF4 `LINK_CNTL2` masks, then likely define VF4 `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields to match the complete VF2/VF3 pattern.
- Companion NBIO 2.3 offset/base-index headers are required to bind these field definitions to actual BIF config-space register addresses.
- Driver source outside this generated header is required to resolve legal values, register access permissions, SR-IOV virtualization behavior, write-clear semantics, polling/timeout expectations, and any sequencing around FLR, link retraining, AER handling, ATS, or ARI enablement.
