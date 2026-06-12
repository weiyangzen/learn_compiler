# Chunk Research: chunk_24a516f3dae1_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 41541-43918

## Scope

This chunk is a generated-style AMD NBIO 7.4 register shift/mask header slice. It contains only C preprocessor constants for hardware register bitfields: no functions, structs, enums, variables, executable statements, locking, validation, or direct MMIO access.

The range starts inside `BIF_CFG_DEV0_EPF0_VF15_0_STATUS`, after the first status shift macros, and continues through the rest of the VF15 PCI configuration-space field definitions. It then covers two PCIe address blocks, `nbio_pcie0_pswusp0_pciedir_p` and the beginning of `nbio_pcie0_pciedir`. The chunk ends at `PCIE_PERF_COUNT0_TXCLK`, before the remaining performance counter register families.

The visible content is organized as register comments and `addressBlock` comments followed by paired field macros:

- `REGISTER__FIELD__SHIFT`: least-significant bit position of a field.
- `REGISTER__FIELD_MASK`: mask for the same field, generally as a 32-bit hexadecimal constant with an `L` suffix.

This chunk contains 2,174 visible `#define` lines. Most complete register groups define an equal number of shift and mask macros, while the chunk boundaries split the first `BIF_CFG_DEV0_EPF0_VF15_0_STATUS` group and the later performance counter sequence.

## APIs

The API surface is the exported macro namespace consumed by AMDGPU NBIO/PCIe register helpers. This slice defines constants for three main hardware surfaces.

The first surface is the `BIF_CFG_DEV0_EPF0_VF15_0_*` PCI configuration-space image for virtual function 15. It includes PCI identity/class/header fields, BARs, subsystem IDs, ROM and capability pointers, interrupt line/pin, PCIe capability registers, device/link capability/control/status registers, MSI and MSI-X capability fields, PCIe vendor-specific enhanced capability fields, Advanced Error Reporting fields, ATS fields, and ARI fields. AER-related groups expose uncorrectable and correctable error status/mask/severity bits, header logs, TLP prefix logs, and AER capability/control metadata.

The second surface is `nbio_pcie0_pswusp0_pciedir_p`, using `PCIEP_*`, `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_FC_*`, `PCIE_LC_*`, `PCIE_LINK_MANAGEMENT_*`, and `PSWUSP0_PCIE_*` prefixes. These macros describe port-side PCIe transmit/receive behavior, credit advertisement and initialization, flow control, error injection, SR-IOV private controls, NAK accounting, link control/training/width/speed, lane equalization, link-management interrupts, L1 PM substate controls, lane ordering, BCH/ECC controls, and 8 GT/s or 16 GT/s equalization coefficient forcing.

The third surface begins `nbio_pcie0_pciedir`, with non-port-prefixed `PCIE_*` macros. It includes reserved/scratch registers, NAK counters, general PCIe control/configuration, transaction tracking address/status, bandwidth by unit ID, RX/TX attribute controls, CI and bus controls, additional link-controller state/status registers, last TLP capture registers, I2C expansion/data registers, hidden config decode controls, CLKREQ mapping, physical-layer control/status, RX advisory drop/unsupported-request policy, SDP control/attribute override fields, and the first TXCLK performance counter controls.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and generated:

1. A `//REGISTER_NAME` or `// addressBlock:` comment identifies the next group.
2. Field `__SHIFT` macros define bit offsets.
3. Matching `_MASK` macros define field masks.
4. Related PCIe blocks are emitted in hardware order: VF PCI config-space, port-side PCIe directory, then common PCIe directory.

Runtime control flow exists only in consuming driver code. That code combines the register address definitions from companion headers with these masks and shifts to compose register writes, extract read values, configure PCIe capabilities, route MSI/MSI-X, manage AER/ATS/ARI state, train and monitor PCIe links, inject or count errors, program flow-control credits, tune equalization, and sample performance counters.

## State And Data Effects

The macros create no mutable software state and have no side effects. They describe hardware state layouts that other code can read or program.

The VF15 BIF configuration fields represent PCI config-space state: command/status bits, revision and class IDs, BAR and ROM base values, subsystem IDs, capability chain pointers, PCIe device/link capability and control fields, MSI/MSI-X table/PBA metadata, AER status/mask/severity/logging state, ATS queue/page/alignment enablement, and ARI function-group metadata.

The `pswusp0_pciedir_p` fields represent PCIe port/link state: request enables, poison and completion behavior, requester IDs, transmit overrides, replay and ACK/NAK handling, advertised and initialized credits for posted/non-posted/completion traffic and VC1, receive credit allocation, physical and transaction error injection controls, SR-IOV privilege behavior, link training state-machine controls, width/speed controls, FTS and L1 PM substate timing, retimer/equalization/coefficient controls, link-management interrupt status/masks, and BCH ECC controls.

The `pciedir` fields represent broader PCIe controller state: control and configuration toggles, timeout and ordering policy, transaction tracking, bandwidth counters, requester/completer attribute overrides, CI slave/master behavior, bus filtering, link-controller state/status registers, captured RX/TX TLP payloads, sideband I2C access, hidden config decode gates, CLKREQ mapping, physical error status, packet drop/UR policy, SDP disconnect/TPH/LTR behavior, and TXCLK performance counter select/count fields.

Full-width fields such as BARs, scratch registers, log registers, last-TLP captures, I2C data, and counter registers use `0xFFFFFFFFL` masks and should be treated as payload fields rather than booleans.

## Dependencies

This chunk depends on the rest of the generated AMD ASIC register header set:

- Register address/offset definitions for these names are in companion NBIO 7.4 headers, not in this `_sh_mask.h` chunk.
- File-level include guards, license/generation metadata, and earlier/later macro families are outside this range.
- AMDGPU register helpers or generated field-table code are expected to combine each `__SHIFT` and `_MASK` pair with matching register addresses.
- Hardware interpretation depends on NBIO/PCIe register specifications and the surrounding AMDGPU driver code that supplies legal values, sequencing, polling, timeout, power-state, and access-type rules.
- The `BIF_CFG_DEV0_EPF0_VF15_0_*` macros are part of a repeated VF configuration-space pattern; earlier chunks contain at least VF14 and the start of VF15, and adjacent chunks may contain other functions or virtual functions.

## Risks And Invariants

- The chunk is not self-contained. It starts after several `BIF_CFG_DEV0_EPF0_VF15_0_STATUS` shift definitions and ends before `PCIE_PERF_COUNT1_TXCLK` and later performance counter groups.
- Exact macro spelling is ABI-like for generated driver code. Renaming, deduplicating across similar VF or PCIe blocks, or converting these macros to another representation would break consumers that rely on preprocessor names.
- Shift/mask pairing is critical. A correct mask with a wrong shift, or mixing fields from similarly named `PCIEP_*`, `PCIE_*`, `PSWUSP0_PCIE_*`, and `BIF_CFG_*` groups, will compile but program the wrong hardware bits.
- Many fields are status, mask, clear, severity, or enable bits for PCIe errors and link-management events. Callers must preserve hardware access semantics such as read-only status, write-one-to-clear, mask-on-write, and severity programming, none of which is encoded by the macro names alone.
- Link training, width, speed, equalization, retimer presence, and coefficient-forcing fields are timing-sensitive and hardware-state-sensitive. Incorrect values can destabilize PCIe link bring-up or recovery.
- Error injection fields are intentionally dangerous. Using the physical or transaction error-injection masks outside controlled test paths can create artificial PCIe faults.
- Repeated credit and flow-control groups distinguish posted, non-posted, completion, and VC1 traffic. Cross-using a mask between these groups may break flow control without a compile-time signal.
- Several fields encode multi-bit values rather than booleans, including payload size, read request size, link speed/width, credits, equalization coefficients, retimer presence, requester IDs, and attribute overrides.
- The `L` suffix and 32-bit hexadecimal widths are part of the generated Linux C style and should be preserved to avoid type and sign-extension surprises in low-level register expressions.

## Unresolved Cross-Chunk References

- Lines before 41541 contain the `BIF_CFG_DEV0_EPF0_VF15_0_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the first `STATUS` field shifts, including `IMMEDIATE_READINESS`, `INT_STATUS`, `CAP_LIST`, `PCI_66_CAP`, `FAST_BACK_CAPABLE`, and `MASTER_DATA_PARITY_ERROR`.
- Lines before 42188 contain the `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` marker for the VF15 config-space block; this chunk only includes its tail.
- Lines after 43918 continue the performance counter section with `PCIE_PERF_COUNT1_TXCLK`, `PCIE_PERF_CNTL_MST_R_CLK`, `PCIE_PERF_COUNT*_*` groups for additional clock domains, and likely the rest of the NBIO 7.4 mask namespace.
- Companion address headers are required to map these field macros to concrete MMIO or config-space offsets.
- Consuming AMDGPU code is required to determine which fields are actively programmed, which are diagnostic-only, and which require special sequencing, locking, polling, or power-domain handling.
