# Chunk Research: chunk_b05e51c75f5c_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

Line range: 120862-123265

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, typedefs, inline helpers, or executable control flow. The visible API surface is 2,174 `#define` lines that expose bit positions and masks for PCIe configuration-space fields.

The range has three main regions:

- Tail of the `BIFPLR0_2` PCIe root-port capability area, beginning mid-register in `PCIE_CORR_ERR_STATUS` and continuing through AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, RP PIO, ESM, and 16 GT/s / 32 GT/s link status/control fields.
- Start and most of the `addressBlock: nbio_pcie0_bifplr1_cfgdecp` block, covering `BIFPLR1_2` conventional PCI/PCIe bridge configuration headers and many PCIe extended capabilities.
- Start of `BIFPLR1_2_PCIE_DPC_STATUS`, ending after the visible `RP_PIO_FIRST_ERROR_POINTER__SHIFT` definition.

## APIs And Macro Surface

All public symbols in this chunk are register bitfield constants. The naming convention is:

- `REGISTER__FIELD__SHIFT`: least-significant bit position for the field.
- `REGISTER__FIELD_MASK`: bit mask for the field in the register value.

The `BIFPLR0_2` tail includes:

- Correctable AER status/mask and advanced error capability control fields: receive errors, bad TLP/DLLP, replay rollover/timeout, advisory nonfatal, internal correctable, header-log overflow, ECRC controls, and first-error pointer fields.
- AER log and root error reporting fields: `PCIE_HDR_LOG0-3`, `PCIE_TLP_PREFIX_LOG0-3`, `PCIE_ROOT_ERR_CMD`, `PCIE_ROOT_ERR_STATUS`, and `PCIE_ERR_SRC_ID`.
- PCIe secondary/link-equalization fields: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, lane error status, and lane 0 through lane 15 equalization controls.
- Access Control Services fields: ACS enhanced capability list, ACS capability bits, and ACS control enables for source validation, translation blocking, peer-to-peer redirects, upstream forwarding, egress control, direct translated P2P, I/O request blocking, memory target access controls, and unclaimed request redirect.
- Multicast fields: MC capability/control, address, receive, block-all, block-untranslated, and overlay BAR registers.
- L1 PM substate fields: capability, control, common-mode restore time, LTR L1.2 threshold, and power-on timing fields.
- Downstream Port Containment and RP PIO fields: DPC capability/control/status/error-source, RP PIO status/mask/severity/sys-error/exception, and PIO header/prefix logs.
- ESM fields: ESM capability list, header, status/control, and frequency capability bitmaps from visible 12.8 GT/s entries through 28.0 GT/s.
- 16 GT/s and 32 GT/s link fields: 16 GT/s capability/control are reserved-only in this slice, while 16 GT/s and 32 GT/s status expose equalization phases and request bits; 32 GT/s capability/control/status additionally expose no-equalization, modified TS, enhanced link behavior, and precoding fields.

The `BIFPLR1_2` block begins at line 121946 and includes:

- Conventional bridge config-space fields: vendor/device ID, command, status, revision/class codes, cache-line/latency/header/BIST, bus numbers, I/O and memory window bases/limits, capability pointer, interrupt line/pin, and extended bridge control.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- Core PCIe capability fields: PCIe capability header, device/link/slot/root capability, control, and status registers, plus PCIe 2.0-style `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI and subsystem ID capability fields: MSI capability list, message control, address/data registers, SSID capability, and MSI map capability.
- PCIe vendor-specific, virtual channel, device serial number, and AER extended capability fields.
- AER/DPC/L1/ACS/MC fields that largely mirror the earlier `BIFPLR0_2` groups for the `BIFPLR1_2` address block.

## Control Flow

There is no runtime control flow. The only ordering is declaration order in the generated header:

1. The slice continues a `BIFPLR0_2_PCIE_CORR_ERR_STATUS` register whose first shift definitions are in the previous chunk.
2. It completes many `BIFPLR0_2` PCIe capability groups and 16 GT/s / 32 GT/s link groups.
3. It opens the `nbio_pcie0_bifplr1_cfgdecp` address block and defines `BIFPLR1_2` bridge config-space fields from basic header registers through DPC status shifts.

Consumers create behavior elsewhere by combining these masks and shifts with register read/write helpers, generated address constants, or PCI config access paths. This chunk performs no validation and contains no conditional compilation.

## State And Hardware Semantics

The state represented here is hardware register state, not C program state. Important state categories visible in this chunk:

- PCI bridge enable/status state: I/O, memory, bus mastering, parity/SERR behavior, interrupt disable, status error latches, class codes, bus numbering, and address window decode fields.
- PCIe endpoint/root-port capability state: maximum payload/read request, phantom functions, extended tags, L0s/L1 latencies, role-based error reporting, link speed/width, ASPM, slot/root interrupt controls, CRS/software visibility, and completion timeout behavior.
- Error reporting state: uncorrectable/correctable error status, masks, severities, header logs, TLP prefix logs, root error command/status, error source IDs, ECRC settings, first-error pointers, and multi-header/log-overflow indicators.
- Link training and equalization state: target/current speed, retrain/link disable/common-clock controls, link training status, lane error status, per-lane downstream/upstream equalization presets, 16 GT/s and 32 GT/s equalization phase completion, modified TS use, enhanced link behavior, and precoding status/request bits.
- Isolation and routing state: ACS capability/control, virtual channel arbitration/resource control, multicast group/window/block/overlay controls, MSI/MSI-map routing, and vendor-specific capability fields.
- Power-management state: PMI power state/PME control, L1 PM substate support/enables, common-mode restore time, LTR thresholds, link activation, and T_POWER_ON fields.
- Containment state: DPC trigger enables, completion/interrupt/correctable-error controls, poisoned TLP egress blocking, software trigger, trigger reason/status, RP busy state, and RP PIO first-error pointer.

## Dependencies

Visible dependencies are generated-header and hardware-contract dependencies rather than C includes:

- These masks require companion register address/offset definitions for NBIO 7.7.0 to select the actual MMIO or PCI configuration-space register before applying the bitfields.
- Downstream AMDGPU register helpers depend on the exact generated spelling of `BIFPLR0_2_*` and `BIFPLR1_2_*` field names for `REG_SET`, `REG_GET`, table generation, or direct mask/shift composition.
- The `BIFPLR0_2` and `BIFPLR1_2` groups represent separate BIF PCIe logical/register blocks. Matching a field mask from one block with the other block's address may compile but target the wrong register namespace.
- Conventional PCI/PCIe semantics are external to this header. For example, status bits may be write-one-to-clear, control bits may require ordered link or power transitions, and advertised capability fields may be read-only.
- Default-value headers exist elsewhere in the tree for related NBIO generations, and address/default headers are needed to connect these field masks to reset values and hardware access paths.

## Risks

- Boundary truncation risk: this range starts at line 120862 inside `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; earlier shift definitions for receive, bad TLP/DLLP, replay, and advisory nonfatal status are outside this chunk.
- Boundary truncation risk: this range ends at line 123265 inside `BIFPLR1_2_PCIE_DPC_STATUS`; all DPC status masks and following DPC error-source/RP PIO fields continue in the next chunk.
- Reserved fields are exposed as generated masks, including reserved-only 16 GT/s capability/control registers. Driver code should not infer writable behavior from the presence of a mask.
- Many status and error fields likely have side-effect semantics when written or cleared. This header does not encode read-only, write-one-to-clear, sticky, or hardware-owned behavior.
- Duplicated `BIFPLR0_2`/`BIFPLR1_2` macro layouts create copy/paste risk. A field name can be semantically identical while still belonging to a different address block.
- Capability list `NEXT_PTR` fields, MSI vectors, VC resources, ACS controls, MC windows, and DPC controls are cross-register protocols. Setting one field in isolation can leave hardware in an inconsistent advertised/configured state.
- Some generated spellings preserve hardware terminology or possible typos, such as `SIGNALED` versus `SIGNAL`, `SURPDN`, `ENHANCED_LINK_BEHAVIOUR`, and double `MASK_MASK` names for mask-register fields. Consumers must use the generated names exactly.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `BIFPLR0_2_PCIE_CORR_ERR_STATUS` and earlier `BIFPLR0_2` AER uncorrectable status/mask/severity definitions.
- Previous chunks likely contain the beginning of the `BIFPLR0_2` address block and address definitions needed to understand how the `BIFPLR0_2` capability groups map into PCIe config space.
- Next chunk should complete `BIFPLR1_2_PCIE_DPC_STATUS` masks and continue with `BIFPLR1_2_PCIE_DPC_ERROR_SOURCE_ID`, RP PIO status/mask/severity/sys-error/exception, logs, ESM, and later link capability groups.
- Other files or chunks are needed to connect these field masks to register offsets, default values, generated accessor tables, and AMDGPU code that actually reads or writes these fields.
