# Chunk Research: chunk_adc3021bf901_0048

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 114250-116668

## Scope

This chunk is a generated AMD NBIO register field header segment. It contains only preprocessor constants for register bit positions and masks, using the repeated shape:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The range begins in the middle of the `BIFPLR2_1_ROM_BASE_ADDR` register definition and then covers most of the remaining `BIFPLR2_1_*` PCIe bridge/root-port configuration field masks for `addressBlock: nbio_pcie0_bifplr2_cfgdecp`. Near the end, it transitions into `addressBlock: nbio_pcie0_bifplr3_cfgdecp` and includes the first `BIFPLR3_1_*` definitions through part of `BIFPLR3_1_COMMAND`.

## APIs And Data Provided

There are no C functions, structs, enums, or runtime APIs in this chunk. The public surface is a large macro namespace consumed by AMDGPU/NBIO code that needs stable symbolic names for register field extraction, composition, and read-modify-write operations.

Main macro groups in this line range:

- Conventional PCI/PCIe bridge configuration fields for `BIFPLR2_1`, including interrupt line/pin, bridge control, vendor capability list, adapter ID, power-management capability/status/control, PCIe capability list, device capability/control/status, link capability/control/status, slot/root capability/control/status, MSI, SSID, MSI map, vendor-specific capability, virtual-channel resources, device serial number, and advanced error reporting.
- AER error/status/logging fields, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, root error command/status, source ID, and TLP prefix logs.
- Secondary PCIe extended capability fields, lane error status, and per-lane equalization controls for lanes 0-15.
- ACS capability/control, multicast capability/control/address/receive/block/overlay registers, L1 PM substate capability/control, DPC capability/control/status/error-source, and root-port PIO status/mask/severity/system-error/exception/header/prefix logs.
- ESM capability/header/status/control fields and large ESM capability registers `PCIE_ESM_CAP_1` through `PCIE_ESM_CAP_7`, covering support/entry/exit timings, equalization phases, modified TS1/TS2 support, SKP OS, no-EI support, supported link speed encodings, and related ESM timing/behavior fields.
- Data Link Feature, PCIe 16 GT capability/control/status/parity/equalization fields, PCIe margining capability/status and per-lane margining control/status for lanes 0-15.
- CCIX capability/header/capability/status/control fields, ESM required/optional capability and control fields, per-lane ESM equalization presets at 20 GT and 25 GT for lanes 0-15, and CCIX translation capability/control fields.
- The beginning of `BIFPLR3_1` definitions: vendor ID, device ID, and a partial `COMMAND` register definition through `PARITY_ERROR_RESPONSE_MASK` at line 116668.

## Control Flow

This chunk has no executable control flow. Its effective "flow" is declarative and follows hardware register layout order:

1. Continue the tail of `BIFPLR2_1` base/bridge PCI config space.
2. Enumerate standard PCIe capabilities and extended capabilities.
3. Enumerate per-lane repeated field sets for link equalization, 16 GT equalization, margining, and CCIX/ESM equalization.
4. End `BIFPLR2_1` with CCIX transaction support/control.
5. Start the next address block, `nbio_pcie0_bifplr3_cfgdecp`, with the first PCI config fields.

Consumers are expected to combine these macros with register addresses from companion `*_d.h` headers and with common bitfield helpers. A typical use reads a register value, applies `FIELD_MASK`, and shifts by `FIELD__SHIFT`; writes usually clear a mask and OR in `(value << SHIFT) & MASK`.

## State And Semantics

The file itself stores no mutable state. The macros describe hardware-visible state in NBIO/PCIe configuration registers.

Important state categories represented here:

- Device enablement and error reporting: command bits, bridge control, device control/status, root control/status, AER status/mask/severity, DPC control/status, and PIO error classifications.
- Link configuration and negotiated state: link speed/width, ASPM/PM settings, retrain/disable bits, equalization status, secondary PCIe link controls, 16 GT status, and ESM link-speed/phase support.
- Power management: PCI PM capability/status/control and L1 PM substate capabilities and thresholds.
- Interrupt and capability discovery: interrupt line/pin, MSI capability and address/data fields, capability IDs, versions, and next pointers for standard and extended capabilities.
- Isolation and peer-to-peer behavior: ACS fields and multicast controls.
- Diagnostics/logging: AER header/prefix logs, RP PIO header/prefix logs, lane error status, parity mismatch status, and per-lane margining status.
- Lane-level training/margining/equalization: repeated lane 0-15 fields expose DSP/USP presets, receiver numbers, margin type, usage model, payload/status, and 20 GT/25 GT ESM presets.
- CCIX and ESM transport behavior: CCIX enablement, optimized TLP format support/control, ESM required/optional features, timeouts, retimer presence, and link reach target.

## Dependencies

Direct dependencies are implicit rather than expressed with `#include` in this chunk:

- Register address definitions in the matching NBIO 7.2.0 register-definition header, commonly the companion `nbio_7_2_0_d.h`.
- AMDGPU/NBIO code that includes this header for symbolic field masks when accessing NBIO PCIe registers.
- Common AMD register access and bitfield helpers/macros used elsewhere in the driver, such as read/write register wrappers and field extraction/composition helpers.
- PCI/PCIe specification semantics for capability IDs, next pointers, command/status bits, AER, ACS, DPC, L1 PM substates, lane margining, equalization, ESM, and CCIX fields.

## Risks And Edge Cases

- The range starts at line 114250 with only `BIFPLR2_1_ROM_BASE_ADDR__BASE_ADDR_MASK`; the corresponding register comment and shift macro are immediately before this chunk. Any per-register inventory should merge with the previous chunk to avoid treating this as a one-line standalone register.
- The range ends at line 116668 in the middle of `BIFPLR3_1_COMMAND`; masks for `AD_STEPPING`, `SERR_EN`, `FAST_B2B_EN`, and `INT_DIS`, plus following `BIFPLR3_1_STATUS`, are outside this chunk.
- Many repeated per-lane definitions are structurally identical but lane-numbered. Mechanical edits, generation bugs, or manual consumers can easily use a lane-N mask with a different lane-N register name; the compiler will not detect semantic lane mismatches.
- These masks use `L`-suffixed constants. Call sites should ensure the target value type is wide enough, especially for full 32-bit masks like `0xFFFFFFFFL` and high-bit masks such as `0xE0000000L` or `0xFFF00000L`.
- Reserved-bit handling is not encoded here. Consumers must not infer that unlisted bits can be modified safely; read-modify-write code should preserve reserved bits unless the hardware programming guide says otherwise.
- Capability-list `NEXT_PTR` fields describe linked capability chains. A wrong address or mask pairing can break capability traversal or expose malformed PCIe config space to higher layers.
- Error/status fields may be write-one-to-clear or have side effects at the hardware level. This header does not encode access type, reset values, or side-effect semantics.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `BIFPLR2_1_ROM_BASE_ADDR` and covers earlier `BIFPLR2_1` PCI bridge base/limit registers before line 114250.
- Next chunk: completes `BIFPLR3_1_COMMAND` and continues `BIFPLR3_1` configuration/capability masks after line 116668.
- Per-file merged research should connect these macros to the matching address definitions and any call sites that use `BIFPLR2_1_*` or `BIFPLR3_1_*` names; this chunk alone does not show those consumers.
