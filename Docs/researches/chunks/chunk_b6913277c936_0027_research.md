# Chunk Research: chunk_b6913277c936_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 63555-65973

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header for AMD GPU PCIe/NBIO registers. It contains C preprocessor `#define` constants only: each visible register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the `BIFPLR0_0_LINK_CAP` field block, continues through most of the `addressBlock: nbio_pcie0_bifplr0_cfgdecp` PCIe capability and enhanced-capability field definitions, then transitions at line 65865 into `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. It ends inside the `BIFPLR1_0_SECONDARY_STATUS` field block.

## APIs And Data Defined

The public API surface is the generated macro namespace itself. Consumers include this header and use constants named like `BIFPLR0_0_<REGISTER>__<FIELD>__SHIFT` and `BIFPLR0_0_<REGISTER>__<FIELD>_MASK` to extract, insert, or update bitfields in NBIO PCIe configuration registers. The same pattern begins for `BIFPLR1_0_*` near the end of the chunk.

Major visible `BIFPLR0_0` field groups include:

- PCIe base capability fields for link, slot, root, Device Capabilities 2, Device Control 2, Device Status 2, Link Capabilities 2, Link Control 2, Link Status 2, and minimal Slot Cap/Control/Status 2 reserved fields.
- MSI, SSID, MSI map, and vendor-specific capability-list/header fields.
- Virtual Channel capability/resource fields for VC0 and VC1, including TC/VC maps, arbitration capability/table-offset fields, resource controls, and negotiation status bits.
- Device serial-number fields and Advanced Error Reporting fields: uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header/prefix logs, root error command/status, and source ID fields.
- Secondary PCIe enhanced capability fields, Link Control 3, lane error status, and per-lane equalization controls for lanes 0-15.
- Access Control Services capability/control fields, including source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, and enhanced capability/E2E TLP prefix related bits.
- Multicast capability/control/address/receive/block/overlay BAR fields.
- L1 PM substate capability/control fields, including ASPM/PCI-PM L1.1/L1.2 support, common-mode restore time, T_POWER_ON scale/value, and LTR L1.2 threshold fields.
- Downstream Port Containment fields and Root Port PIO error fields: DPC capabilities, control/status, source ID, PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- Extended Speed Mode fields: ESM capability-list/header/status/control, large bitmaps of supported ESM data rates from 8.0 GT/s through 28.0 GT/s, and per-lane 20GT/25GT equalization preset fields for lanes 0-15.
- Data Link Feature, 16GT PHY, PCIe lane margining, CCIX, CCIX transaction, and 32GT link capability/control/status fields.

The final part defines the beginning of `BIFPLR1_0` bridge-style PCI configuration field macros: vendor/device IDs, command/status, revision/interface/class fields, cache line/latency/header/BIST, subordinate-bus numbering, I/O base/limit, and the start of secondary-status bits.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through code that reads or writes PCIe/NBIO configuration registers:

1. Driver code includes this generated `*_sh_mask.h` file along with generated offset headers for the same ASIC.
2. Register helper macros use the `__SHIFT` and `_MASK` constants to encode field values, mask off existing bits, or decode register values returned by MMIO/PCIe config-space reads.
3. Higher-level PCIe/NBIO logic can branch on decoded fields such as link speed/width, equalization status, AER/DPC error status, ACS capability, DLF support, margining readiness, CCIX capability, or BIFPLR1 bridge command/status fields.

The chunk therefore supplies the bit-layout contract used by executable code elsewhere. A wrong shift or mask compiles cleanly but can make later driver logic observe the wrong capability bit, clear the wrong sticky status bit, or program the wrong control field.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields for later consumers.

State represented by the visible macros includes:

- PCIe link capability, control, and status state, including negotiated speed/width, retraining, common clock configuration, ASPM/L1 exit latency, target link speed, link equalization, de-emphasis, compliance/SOS controls, and 16GT/32GT-specific status.
- Hot-plug slot capability/control/status state and root PME/error reporting state.
- PCIe error reporting state across AER, DPC, root-port PIO, TLP header logs, TLP prefix logs, source IDs, severity masks, and interrupt/report enable bits.
- Capability-chain metadata state through repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields on enhanced capability list headers.
- PCIe services/capabilities state for MSI, SSID, MSI mapping, vendor-specific capability data, VC resources, ACS, multicast, L1 PM substates, DLF, margining, CCIX, and CCIX transaction mode.
- Per-lane PHY training and test state for 16GT equalization, 20GT/25GT ESM equalization presets, and margining control/status on lanes 0-15.
- The beginning of BIFPLR1 bridge configuration state, including command enables, error/status flags, class code bytes, bus numbering, I/O window limits, and secondary-status error flags.

Many status fields are likely write-one-to-clear or read-sensitive in hardware, but this header does not encode access semantics. It only names bit positions and masks.

## Dependencies

- This chunk depends on the rest of `nbio_7_7_0_sh_mask.h` for a complete ASIC macro API. The line range is not a standalone header and has no local include guard.
- The matching offset/address definitions for these register names are expected in the companion NBIO 7.7.0 offset header under the same `asic_reg/nbio` generated family. This chunk provides field layouts, not register addresses.
- Consumers depend on AMDGPU/NBIO register access helpers and common bitfield helpers that apply masks and shifts. Those helpers are outside this chunk.
- The macro names must match generated register-list code and token-pasting conventions. Register base names such as `BIFPLR0_0_PCIE_UNCORR_ERR_STATUS` and `BIFPLR1_0_COMMAND` are part of the compile-time API.
- PCIe semantics are inherited from the hardware register specification: capability-list headers, AER, VC, ACS, DPC, L1 PM substates, DLF, lane margining, CCIX, and bridge configuration fields all rely on external PCIe/NBIO definitions not present in this chunk.

## Risks And Invariants

- Exact shift/mask pairing is the core invariant. For each field, the `__SHIFT` value must correspond to the low bit of the matching `_MASK`; changing either side silently corrupts field encode/decode.
- Numeric suffixes and lane numbers are significant. Repeated lane blocks for lanes 0-15 at 16GT, 20GT, 25GT, and margining have nearly identical masks; copy or generation errors can target the wrong lane while still compiling.
- Several fields intentionally use reserved or sparse bit ranges. Validators should not assume masks are contiguous from bit 0 or that unused gaps imply missing fields.
- Repeated enhanced capability headers have the same `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layout with different register prefixes. Prefix identity is still important because token-pasting consumers select fields by register name.
- Error-status, error-mask, and error-severity blocks share similar field names but have different semantic roles. Mixing macros between these groups would be a serious behavioral bug even when bit positions match.
- Some fields have names ending in `MASK` within a register whose macro suffix also ends in `_MASK`, for example `BIFPLR0_0_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This double `MASK` spelling is generated API and should not be "cleaned up."
- Boundary-local completeness checks will be misleading: the chunk begins after the first `BIFPLR0_0_LINK_CAP` shift definitions and ends before all `BIFPLR1_0_SECONDARY_STATUS` mask definitions plus following BIFPLR1 blocks.
- Manual edits to this file are high risk because generated headers are broad hardware contracts. Even whitespace-preserving renames can break code that references exact macro identifiers.

## Unresolved Cross-Chunk References

- Lines before 63555 contain the start of `BIFPLR0_0_LINK_CAP` and earlier BIFPLR0 fields such as Device Status. This chunk only shows the tail of `LINK_CAP` and cannot verify that all its shifts and masks are complete.
- Lines after 65973 contain the remainder of `BIFPLR1_0_SECONDARY_STATUS`, additional BIFPLR1 bridge window/base/limit fields, later BIFPLR1 PCIe capability fields, and the eventual close of the generated header.
- Register offsets and base indices are not visible here; the companion offset header is required to map these field masks to actual MMIO/config-space addresses.
- The driver code paths that consume these macros are outside the chunk, so actual access ordering, locking, polling, interrupt handling, and write-one-to-clear behavior cannot be confirmed from this range alone.
- The generator input or hardware database for NBIO 7.7.0 is not present, so the authoritative reason for reserved fields, sparse masks, capability-list ordering, and ESM data-rate coverage remains external.
