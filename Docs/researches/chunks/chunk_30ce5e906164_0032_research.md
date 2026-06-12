# Chunk Research: chunk_30ce5e906164_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 75823-78257

## Scope

This chunk is a preprocessor macro slice of the generated AMD NBIO 7.2.0 register field mask header. It contains no C functions, types, inline helpers, conditionals, includes, or executable statements. Its API surface is a dense set of `#define` constants for PCIe/NBIO register fields.

The range starts inside `BIFPLR1_0_PCIE_ESM_CAP_7`, then covers the tail of the `BIFPLR1_0` PCIe extended-speed/CCIX-related capability field definitions. It then enters `addressBlock: nbio_pcie0_bifplr2_cfgdecp` and defines most of the visible `BIFPLR2_0` PCI/PCIe configuration-space field masks from base PCI identification through part of the PCIe ESM capability bitmap family.

## APIs And Symbols

The visible API consists of 2,162 macro definitions. Each register field is generally represented as:

- `...__FIELD__SHIFT`: bit offset for encoding or decoding a field.
- `...__FIELD_MASK`: bit mask for isolating the same field.

Major `BIFPLR1_0` groups visible in this chunk:

- Tail of `PCIE_ESM_CAP_7`, with ESM support bits from `ESM_25P0G` through `ESM_28P0G`.
- Data Link Feature extended capability fields: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS`.
- PCIe 16 GT capability fields: `PCIE_PHY_16GT_ENH_CAP_LIST`, `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, local/RTM parity mismatch status, and per-lane equalization controls for lanes 0-15.
- PCIe receiver margining fields: `PCIE_MARGINING_ENH_CAP_LIST`, port capability/status, and per-lane margining control/status for lanes 0-15.
- CCIX and ESM fields: `PCIE_CCIX_CAP_LIST`, CCIX headers, CCIX capabilities, required/optional ESM capability, ESM status/control, per-lane ESM equalization controls for 20 GT and 25 GT, and CCIX optimized TLP format capability/control.

Major `BIFPLR2_0` groups visible in this chunk:

- Base PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, I/O and memory windows, ROM base, interrupt line/pin, bridge control, vendor capability, adapter ID, PMI, PCIe capability, device/link/slot/root capability-control-status sets, and PCIe capability version 2 fields.
- Interrupt and identity capabilities: MSI capability list/control/address/data, SSID, and MSI map capability.
- PCIe extended capabilities: vendor-specific extended capability, virtual channel capability/resource controls for VC0 and VC1, device serial number, Advanced Error Reporting, secondary PCIe link/equalization controls, ACS, multicast, L1 PM sub-states, Downstream Port Containment, Root Port PIO status/mask/severity/system-error/exception/logging, and ESM capability/header/status/control fields.
- Per-lane structures: `BIFPLR2_0_PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15, with downstream/upstream TX preset and RX preset hint masks.
- ESM bitmaps at the end: `PCIE_ESM_CAP_1` through the beginning of `PCIE_ESM_CAP_5`, covering data-rate support bits from `ESM_2P5G`/low-rate entries through `ESM_21P9G` shifts and the first masks for `ESM_19P0G` and `ESM_19P1G`.

## Control Flow

There is no runtime control flow. The only behavior is C preprocessing: consumers include this header and use the symbols as compile-time constants in register read/modify/write operations or decode paths.

The text is structurally ordered by generated comment headers. Register groups are adjacent, and the `addressBlock` comment at line 76530 marks a namespace transition from `BIFPLR1_0` to `BIFPLR2_0`, but the C compiler does not enforce this grouping.

## State Model

No software storage is declared or mutated in this chunk. The macros describe external hardware register state:

- `_SHIFT` values define field start positions inside 16-bit or 32-bit PCI/PCIe config registers.
- `_MASK` values define field widths and valid bit positions.
- Names encode intended semantics such as capability bits, enable bits, status bits, error masks, error severity bits, log dwords, address windows, MSI routing, link training state, power-management timing, DPC state, ACS policy, and ESM supported speeds.

Several field families represent hardware state with write-sensitive behavior in consumers, including command enables, bus-mastering, interrupt disable, PME status/control, link retrain/disable, MSI enable, AER status/mask/severity, ECRC generation/checking, ACS redirect controls, L1 PM sub-state controls, DPC trigger/control/status, and ESM control/status. This header does not specify reset values, access sizes, write-one-to-clear policy, or sequencing.

## Dependencies

This chunk depends on the broader generated AMD register-header convention:

- Register address or offset definitions are expected in companion NBIO headers; this file only supplies field shifts and masks.
- Consumers are expected to combine these constants with AMDGPU register access helpers or PCI configuration access code elsewhere in the Linux DRM AMD tree.
- Correct interpretation depends on PCI/PCIe configuration-space semantics, including capability lists, extended capabilities, MSI, power management, AER, ACS, VC, L1 PM sub-states, DPC, Root Port PIO, link equalization, CCIX, and ESM.
- The `BIFPLR1_0` and `BIFPLR2_0` prefixes are part of the hardware namespace. Matching register offsets, base instances, and access paths must be supplied outside this chunk.

There are no macro functions or local calculations here. Each constant is standalone numeric data emitted into the preprocessor namespace.

## Risks

- The chunk begins mid-register inside `BIFPLR1_0_PCIE_ESM_CAP_7`; earlier shifts for `ESM_25P0G` through `ESM_27P5G` and the register comment are outside this line range. A whole-register summary must include the preceding chunk.
- The chunk ends mid-register inside `BIFPLR2_0_PCIE_ESM_CAP_5`; only shifts and the first two masks are visible for that register. The remaining masks for `ESM_19P2G` and later rates are in the following chunk.
- Generated mask headers are fragile API data. A one-bit drift in a `_SHIFT` or `_MASK` value would compile cleanly but could misprogram PCIe/NBIO hardware or misdecode hardware status.
- Some visible masks describe side-effecting or sticky status registers, especially AER, DPC, PME, Root Port PIO, and link control/status fields. The safety policy is not encoded here, so consumer code must know which fields are read-only, write-one-to-clear, or require protected sequencing.
- Many per-lane and per-speed definitions are repetitive. Visual review is prone to missing copy-generation errors, lane index mismatches, or inconsistent suffix changes.
- Capability-list `CAP_ID`, `CAP_VER`, and `NEXT_PTR` masks must align with companion address definitions and PCIe capability chain layout. This chunk cannot verify that the visible fields are placed at the correct offsets.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the start of `BIFPLR1_0_PCIE_ESM_CAP_7`, including the register comment and earlier ESM support shift definitions.
- Following chunk: needed for the rest of `BIFPLR2_0_PCIE_ESM_CAP_5` masks and likely later `BIFPLR2_0` ESM capability registers.
- Companion offset/address headers: required to map these masks to actual config-space offsets under `nbio_pcie0_bifplr2_cfgdecp` and the earlier `BIFPLR1_0` block.
- Runtime consumers: required to establish access width, read/write permissions, clear semantics, lock/protection requirements, and ordering for PCIe link, error handling, DPC, ACS, L1 PM, CCIX, and ESM programming.
