# Chunk Research: chunk_749f3c1605df_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 75628-77997

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.7.0 shift/mask header slice. It exposes C preprocessor constants for PCIe/NBIO hardware register fields; it contains no functions, structs, enums, inline helpers, conditionals, or executable C logic.

The range starts in the middle of the `BIFPLR4_0_PCIE_ESM_CAP_7` mask list, covers the remaining `BIFPLR4_0` PCIe enhanced capability, link equalization, margining, CCIX, and 32 GT/s link-status definitions, then enters `addressBlock: nbio_pcie0_bifp0_pciedir_p` and defines the full visible `BIFP0_0` PCIe port/link-control block through flow-control credit registers. It ends in `addressBlock: nbio_pcie0_bifp1_pciedir_p` partway through `BIFP1_0_PCIE_RX_CNTL`.

Within this line range there are 2,169 `#define` entries across 196 register comment groups. The visible namespace split is approximately 621 `BIFPLR4_0` definitions, 1,440 `BIFP0_0` definitions, and 108 `BIFP1_0` definitions.

## APIs And Symbols

The API surface is purely macro-based:

- `REGISTER__FIELD__SHIFT` gives the bit offset for encoding or decoding a field.
- `REGISTER__FIELD_MASK` gives the bit mask for isolating, clearing, or preserving that field.
- Register comment markers such as `//BIFP0_0_PCIE_LC_SPEED_CNTL` group the following field constants, but the grouping is informational to humans and generators only.
- Address-block comments identify generated register-address namespaces, but this file does not provide the actual addresses.

Major `BIFPLR4_0` groups visible in this chunk:

- Tail of `PCIE_ESM_CAP_7`, with ESM capability masks for data rates from `ESM_26P8G` through `ESM_28P0G`.
- Data Link Feature and PHY enhanced capability list registers: `PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, `DATA_LINK_FEATURE_STATUS`, and `PCIE_PHY_16GT_ENH_CAP_LIST`.
- 16 GT/s link capability/control/status and parity mismatch status: `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, `LOCAL_PARITY_MISMATCH_STATUS_16GT`, `RTM1_PARITY_MISMATCH_STATUS_16GT`, and `RTM2_PARITY_MISMATCH_STATUS_16GT`.
- Per-lane 16 GT/s equalization controls for lanes 0-15, each defining downstream/upstream TX preset fields.
- PCIe margining capability and per-lane margining controls/status for lanes 0-15, including receiver number, margin type, usage model, and payload fields.
- CCIX capability structures: `PCIE_CCIX_CAP_LIST`, `PCIE_CCIX_HEADER_1`, `PCIE_CCIX_HEADER_2`, `PCIE_CCIX_CAP`, required/optional ESM capability, ESM status/control, and CCIX transport capability/control.
- Per-lane ESM equalization controls for 20 GT/s and 25 GT/s, lanes 0-15.
- 32 GT/s link capability/control/status fields, including supported link speeds, alternate protocols, precoding, equalization bypass, modified training sets, enhanced link behavior control, and equalization status.

Major `BIFP0_0` groups visible in this chunk:

- Port directory basics: reserved and scratch registers, port control, TX requester ID, physical lane reversal/width status, error control, RX control, expected sequence number, vendor-specific RX data, `RX_CNTL3`, and RX credit allocation for posted, non-posted, and completion traffic.
- Error injection and counters: physical error injection, transaction-layer error injection, and NAK counter fields.
- Link-control core: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, bandwidth-change control, CDR control, lane control, link-management mask, strap fields, L1 PM substate registers, BCH ECC control, fine-grain clock-gate overrides, save/restore registers, and second speed-control register.
- Equalization and coefficient programming: force coefficient registers 1-3, best equalization settings, and force equalization request coefficient registers 1-3.
- Transmit and flow-control registers: TX sequence/replay, ACK latency limit, FCU threshold, vendor-specific TX data, NOP DLLP, request-number control, advertised/initial posted, non-posted, and completion credits, TX credit status, and current flow-control credit registers for VC0 and VC1.

The visible `BIFP1_0` section begins the next PCIe directory block. It mirrors the early `BIFP0_0` shape through reserved, scratch, port control, requester ID, lane status, error control, and the first shift/mask definitions of RX control, but this chunk ends before that register is complete.

## Control Flow

There is no runtime control flow. This header contributes compile-time constants that downstream C code can use in register read/modify/write sequences.

The only visible ordering is generated structural ordering:

1. Finish the tail of the previous `BIFPLR4_0_PCIE_ESM_CAP_7` register.
2. Define `BIFPLR4_0` PCIe enhanced capability, data-link feature, 16 GT/s PHY/link/equalization, margining, CCIX, 20/25 GT/s ESM equalization, and 32 GT/s link-status field constants.
3. Start the `nbio_pcie0_bifp0_pciedir_p` address block and define the `BIFP0_0` PCIe port directory, link controller, strap, power-management, equalization, TX, and flow-control field constants.
4. Start the `nbio_pcie0_bifp1_pciedir_p` address block and define the beginning of the matching `BIFP1_0` port directory constants.

Downstream control flow is external: consumers choose when to read, mask, shift, write, poll, or preserve fields. This chunk does not encode access rules, sequencing, delays, reset behavior, or locking.

## State And Data Model

No software storage is declared or mutated here. The macros describe bit layout for hardware state:

- Capability-list state: capability IDs, versions, next pointers, and capability/status bits for DLF, PHY, CCIX, margining, and high-speed PCIe links.
- Link-training state: equalization completion phases, parity mismatch status, lane TX presets, link width, lane reversal, negotiated/current/advertised data rates, training timers, reconfiguration controls, FTS counts, link-controller state snapshots, bandwidth-change status, and CDR control fields.
- Margining state: per-lane receiver selection, margin type, usage model, payload, and matching status mirrors.
- CCIX/ESM state: supported CCIX request/response, ESM required/optional capability, ESM status/control, per-lane ESM presets for 20 GT/s and 25 GT/s, and 32 GT/s equalization/precoding behavior.
- Port and requester state: port request enable, snoop override, hotplug/PME/power-fault controls, completion payload settings, requester IDs, and software requester IDs.
- Error and RX policy state: error reporting disable, ECRC/LCRC/poison generation, AER log timer controls, buffer halt/reset bits, RX ignore masks for many TLP error classes, completion timeout controls, PASID/prefix ignore fields, TPH disable, DPC trigger bits, and error injection controls.
- Power-management and strap state: link controller strap fields, L1 PM substate controls, clock gating override masks, save/restore fields, and link management mask fields.
- TX and flow-control state: replay/sequence behavior, ACK latency limit, credit thresholds, advertised/initial/current posted/non-posted/completion credits, VC1 credit fields, and credit error/current-status bits.

Most masks are 32-bit literals with an `L` suffix. Some narrow registers use masks such as `0x0FL`, `0xF0L`, or `0x0001L`, but the chunk itself does not define access width; consumers need companion register address metadata and hardware documentation.

## Dependencies

This chunk depends on the surrounding generated AMD ASIC register include ecosystem:

- Companion NBIO 7.7.0 address/offset headers are required to map these field masks to concrete register offsets.
- Earlier and later chunks of `nbio_7_7_0_sh_mask.h` contain incomplete register groups that cross this chunk boundary.
- AMDGPU register access helpers elsewhere in the driver are expected to combine address macros, `_MASK`, and `__SHIFT` constants for read/modify/write operations.
- Correct interpretation depends on PCIe and CCIX hardware semantics: link training, equalization, data-link feature exchange, lane margining, PCIe power management, AER/DPC error handling, credit accounting, and virtual channel flow control.

The macros are independent constants in C preprocessing terms. There are no local macro functions or computed definitions that depend on values defined elsewhere in this chunk.

## Risks And Edge Cases

- The first 13 lines are only the tail masks of `BIFPLR4_0_PCIE_ESM_CAP_7`; the matching shift definitions and earlier ESM capability masks are outside this range.
- The final lines end in the middle of `BIFP1_0_PCIE_RX_CNTL`; only its initial shift definitions and first four masks are visible, so this chunk cannot describe the complete BIFP1 RX-control register.
- Generated register names are long and repetitive. Using a `BIFP0_0` macro against a `BIFP1_0` register, or a 20 GT/s ESM lane macro against a 25 GT/s register, can compile cleanly while programming the wrong field.
- Several fields represent active hardware controls or fault-injection paths, including link retraining/reconfiguration, speed override, lane power controls, error injection, RX error ignore bits, DPC trigger bits, PME/hotplug controls, and credit initialization. The header does not document required sequencing or side effects.
- Reserved/full-width masks such as `RESERVED_MASK 0xFFFFFFFFL` should not be treated as permission to write arbitrary values. Consumers must preserve reserved bits unless an authoritative programming sequence says otherwise.
- Per-lane definitions for lanes 0-15 are structurally repeated. Copy-generation drift or manual edits would be difficult to detect visually and could silently break only selected lanes or speeds.
- Credit and flow-control masks split data/header counts across fields and sometimes across VC0/VC1 variants. Mixing advertised, initial, current, posted, non-posted, and completion credit fields can lead to valid C code with invalid PCIe credit programming.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the beginning of `BIFPLR4_0_PCIE_ESM_CAP_7`, including its register marker, shift definitions, and earlier ESM capability fields.
- Following chunk: needed for the rest of `BIFP1_0_PCIE_RX_CNTL` and likely the remaining `BIFP1_0` PCIe port/link-control registers that mirror or extend the `BIFP0_0` block.
- Companion generated address headers: needed to bind `BIFPLR4_0`, `BIFP0_0`, and `BIFP1_0` field masks to actual hardware register offsets.
- Runtime AMDGPU/NBIO/PCIe code: needed to determine which fields are read-only, write-one-to-clear, write-one-to-set, write-sensitive, protected by link state, or safe only during initialization/reset.
