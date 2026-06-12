# Chunk Research: chunk_8becbf29fd4b_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 128041-130446

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and `_MASK` definitions grouped by generated `//<register>` comments. There are no functions, structs, enums, runtime branches, loops, variables, or direct hardware reads/writes in this line range.

The slice covers 2,406 source lines and contains 2,178 `#define` lines: 1,090 shift constants and 1,126 mask constants. It starts in the middle of `BIFPLR4_2_DEVICE_CNTL`, covers the remaining and extended PCIe capability surface for `BIFPLR4_2`, then switches at line 129730 into `addressBlock: nbio_pcie1_bifplr0_cfgdecp`. From there it defines compact PCI bridge/root-port capability groups for `BIFPLR0_3`, `BIFPLR1_3`, `BIFPLR2_3`, and `BIFPLR3_3`, and begins `BIFPLR4_3` before ending inside `BIFPLR4_3_SLOT_CAP`.

## APIs And Macro Surface

The exported API is a flat C macro namespace consumed by AMDGPU NBIO/PCIe register access code and generated register helpers:

- `BIFPLR4_2_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR4_2_<REGISTER>__<FIELD>_MASK` describe bit positions and raw masks for the tail of PCIe root-port/function 4 instance 2 configuration fields.
- `BIFPLR0_3_...` through `BIFPLR4_3_...` describe equivalent PCI bridge/root-port fields for the `nbio_pcie1_bifplr*_cfgdecp` address blocks.
- `//BIFPLR...` comments name the register whose field macros follow; `// addressBlock:` comments mark generated register address-block boundaries. These comments do not emit C symbols.

The `BIFPLR4_2` portion includes:

- Tail `DEVICE_CNTL` masks, then `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `ROOT_CNTL`, `ROOT_CAP`, and `ROOT_STATUS`.
- PCIe extended capability groups for `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI, SSID, MSI map, vendor-specific capability, virtual-channel capability/control/status, VC0/VC1 resource capability/control/status, and device serial number fields.
- Advanced Error Reporting fields: uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header logs, root error command/status, error source IDs, and TLP prefix logs.
- Secondary PCIe capability fields including link control 3, lane error status, and per-lane 8 GT/s equalization controls for lanes 0-15.
- ACS capability/control, Multicast capability/control/address/receive/block/overlay BAR fields, L1 PM substate capability/control fields, DPC capability/control/status/error-source fields, root-port PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- ESM capability list, headers, status, control, and large ESM support bitmaps across `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, representing supported signaling/data-rate points.
- 16 GT/s and 32 GT/s link capability/control/status fields, including equalization completion phases, link equalization request, modified TS usage, transmitter precoding, and no-equalization-needed indications.

The `BIFPLR0_3`, `BIFPLR1_3`, `BIFPLR2_3`, and `BIFPLR3_3` portions are repeated compact bridge-window groups. Each defines fields for:

- `SUB_BUS_NUMBER_LATENCY`: primary, secondary, subordinate bus number, and secondary latency timer fields.
- `IO_BASE_LIMIT`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `PREF_BASE_UPPER`, `PREF_LIMIT_UPPER`, and `IO_BASE_LIMIT_HI`: downstream I/O, memory, and prefetchable memory aperture fields.
- `SECONDARY_STATUS`: PCI bridge error/status bits such as parity, target abort, master abort, system error, and DEVSEL timing.
- `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`: hotplug/slot presence, indicator, power controller, interlock, in-band presence-detect, and reserved slot-2 fields.
- `SSID_CAP_LIST` and `SSID_CAP`: capability-list metadata and subsystem vendor/device ID fields.

The visible `BIFPLR4_3` portion starts the same compact bridge group with bus numbering, I/O/memory/prefetchable windows, secondary status, and the beginning of `SLOT_CAP`.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro substitution:

1. A register comment identifies the register group.
2. Field `__SHIFT` macros appear in bit-position order.
3. Matching `_MASK` macros follow in the same field order.
4. A new register comment starts the next register group.

Runtime sequencing is implied by the represented hardware features, not implemented here. External code reads or writes a hardware register value, masks and shifts fields with these constants, and uses register access helpers outside this header. Likely call-site workflows include PCIe link configuration, hotplug/slot status handling, root error reporting, AER status clearing or masking, ACS enablement, DPC handling, L1 PM substate setup, bridge-window programming, and link equalization diagnostics.

## State And Data Semantics

This header owns no mutable software state. The state described by the macros lives in NBIO PCI/PCIe configuration registers for AMD GPU PCIe root-port/link blocks.

Important state domains visible in this chunk include:

- PCIe device/link/slot/root state: payload and read request sizing, relaxed ordering, no-snoop, error reporting enables, PME, CRS visibility, link speed/width, retrain controls, ASPM-like power controls, slot hotplug bits, and link bandwidth notifications.
- PCIe capability metadata: standard and enhanced capability IDs, versions, next pointers, MSI, SSID, vendor-specific blocks, virtual channels, device serial numbers, ACS, multicast, L1 PM substates, DPC, ESM, and 16 GT/s or 32 GT/s capability groups.
- Error and diagnostics state: AER uncorrectable/correctable statuses, masks, severity bits, ECRC controls, root error status, error source IDs, header logs, TLP prefix logs, DPC status, root-port PIO status/mask/severity/system-error/exception fields, and PIO logs.
- Link training and equalization state: 8 GT/s per-lane downstream/upstream port numbers and transmit presets, 16 GT/s phase completion flags, and 32 GT/s modified TS and transmitter precoding status/control bits.
- Bridge routing state for `BIFPLR*_3`: primary/secondary/subordinate buses, I/O windows, memory windows, prefetchable windows including upper 32-bit ranges, and secondary status/error bits.
- Slot state for each compact bridge block: capability flags, interrupt enables, attention/power indicator controls, power-controller control, electromechanical interlock, presence detect, hotplug, data-link-state change, and in-band presence-detect disable.

Many fields represent status, sticky error status, interrupt enables, mask bits, capability constants, write-one-to-clear status, or control bits. This chunk does not encode reset values, access permissions, write-one-to-clear behavior, reserved-bit preservation rules, legal field values, or required hardware programming order.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become useful when paired with:

- The matching NBIO 7.7.0 register address header that defines offsets or indexed addresses for the same `BIFPLR4_2` and `BIFPLR*_3` register names.
- AMDGPU/SOC15/NBIO register access helpers that read or write NBIO and PCIe configuration spaces.
- AMDGPU bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or local equivalents that combine a register value with a `*_MASK` and `__SHIFT`.
- PCI/PCIe architectural semantics for device/link/slot/root capabilities, MSI, AER, ACS, VC, multicast, L1 PM substates, DPC, ESM, bridge apertures, and link equalization.

The chunk also depends structurally on adjacent chunks because this generated header is split through long repeated register blocks. The macro names here assume that the register address macros and neighboring field definitions remain aligned with the same generated register model.

## Risks

- The chunk starts mid-register. `BIFPLR4_2_DEVICE_CNTL` register comment and all `__SHIFT` definitions are above line 128041; this slice begins with only the later `_MASK` definitions for that register.
- The chunk ends mid-register. `BIFPLR4_3_SLOT_CAP` continues after line 130446 with additional mask definitions, so the visible slice alone does not contain the complete slot capability register group.
- The repeated `BIFPLR0_3` through `BIFPLR4_3` blocks are visually similar and differ mainly by prefix. C macros provide no type safety, so code can accidentally combine one block's mask with another block's register address.
- AER, DPC, root-port PIO, and secondary status fields mix status, mask, severity, clear, and reporting-control concepts in adjacent macro names. Confusing these can suppress faults, misclassify errors, or clear diagnostics unexpectedly.
- Bridge aperture fields are routing-sensitive. Incorrect bus-number, I/O base/limit, memory base/limit, or prefetchable-window programming can break enumeration or expose unintended downstream address ranges.
- Link training, ESM, 16 GT/s, and 32 GT/s equalization fields are timing- and sequence-sensitive. The masks do not document required handshakes, polling conditions, or hardware errata.
- Slot and PME/interrupt control fields can affect interrupt delivery. Incorrect enable/disable or clear sequencing may lose hotplug/error events or create repeated interrupts.
- Capability-list and enhanced capability fields are layout metadata; treating `CAP_ID`, `CAP_VER`, or `NEXT_PTR` as generic writable controls would be a misuse unless a hardware-specific path explicitly allows it.
- Reserved fields and full-width log fields lack access-mode annotations in this header. Read/modify/write users must preserve reserved bits and follow hardware-defined side effects outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `BIFPLR4_2_DEVICE_CNTL`, including its register comment and shift definitions, is above line 128041.
- Next chunk: the rest of `BIFPLR4_3_SLOT_CAP`, followed by likely `BIFPLR4_3_SLOT_CNTL`, `SLOT_STATUS`, slot-2, and SSID fields, continues after line 130446.
- Earlier chunks are needed to reconstruct the beginning of the `BIFPLR4_2` PCIe/root-port configuration block before `DEVICE_CNTL`.
- Later chunks are needed to confirm whether `BIFPLR4_3` completes the same compact bridge register pattern as `BIFPLR0_3` through `BIFPLR3_3`.
- Register address macros are outside this mask-header slice, so this report cannot map field groups to exact register offsets or direct/indirect access paths.
- Runtime users and sequencing are outside this chunk. AER clearing, DPC handling, PIO logging, ACS setup, L1 PM substate programming, ESM/link equalization, and bridge-window setup must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.
