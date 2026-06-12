# Chunk Research: chunk_0ad252b4f7a4_0038

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 90357-92703

## Scope

This chunk is a generated-style C preprocessor register field map for AMD NBIO 7.2.0 PCIe/BIF port registers. It contains only `#define` constants and register-block comments; there are no C functions, structs, enums, storage definitions, or executable statements.

The range starts in the middle of the `BIFP0_PCIE_LINK_MANAGEMENT_STATUS` mask group, then completes additional `BIFP0` link-management and link-controller definitions. It then covers a large contiguous `addressBlock: nbio_pcie0_bifp1_pciedir_p` block for `BIFP1`, and ends inside the early `BIFP2` receive-credit definitions.

## APIs And Exposed Constants

The public interface exposed by this chunk is a set of macro constants named with the pattern:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers use the `SHIFT` value to position field values and the `MASK` value to isolate or update that field inside the corresponding MMIO register. The register address constants are not visible in this chunk; this file supplies field-level bit layout only.

Major groups visible in this chunk:

- `BIFP0_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP0_PCIE_LINK_MANAGEMENT_MASK`, and `BIFP0_PCIE_LINK_MANAGEMENT_CNTL`: link speed, width, power-state, bandwidth, equalization, ESM request, and PLL-setting event bits for port 0.
- `BIFP0_PCIEP_STRAP_*`, `BIFP0_PCIE_LC_L1_PM_SUBSTATE*`, `BIFP0_PCIE_LC_CNTL8` through `CNTL12`, and `BIFP0_PCIE_LC_SAVE_RESTORE_*`: port 0 straps, L1 substate timing, link-controller tuning, equalization, clock gating, PHY/recovery behavior, and save/restore fields.
- Full `BIFP1_PCIEP_*`, `BIFP1_PCIE_TX_*`, `BIFP1_PCIE_RX_*`, `BIFP1_PCIE_FC_*`, `BIFP1_PCIE_CCIX_*`, `BIFP1_PCIE_ERR_*`, and `BIFP1_PCIE_LC_*` field sets for the `nbio_pcie0_bifp1_pciedir_p` address block.
- Initial `BIFP2_PCIEP_*`, `BIFP2_PCIE_TX_*`, `BIFP2_PCIE_FC_*`, `BIFP2_PCIE_ERR_CNTL`, `BIFP2_PCIE_RX_CNTL`, `BIFP2_PCIE_RX_EXPECTED_SEQNUM`, `BIFP2_PCIE_RX_VENDOR_SPECIFIC`, `BIFP2_PCIE_RX_CNTL3`, and the start of RX credit allocation fields for port 2.

Notable field categories:

- Link management status/mask/control: speed and width update events, failed negotiation, bandwidth hints, link power-state changes, equalization requests, ESM requests, and low-speed immediate requests.
- Link-controller state: `LC_STATE*`, training control, link width control, speed control, BW change control, CDR, lane corruption, L0/L1/L23 behavior, recovery, SRIS/SRNS, PLL/rate change, and RX standby handling.
- Equalization and coefficient control: forced 8GT and 16GT coefficients, best EQ settings, preset controls, FS/LF partner settings, and EQ request-phase overrides.
- Transaction/data-link control: TX requester IDs, sequence/replay counters, ACK latency, NOP DLLP, skid control, advertised/init/status credits, FCU thresholds, and RX expected sequence number.
- Flow control: posted, non-posted, completion, and VC1 credit fields for both advertised/init/status style registers and received credit allocation.
- Error handling and injection: error reporting disable bits, ECRC/LCRC generation/drop controls, AER private masks/triggers, physical-layer and transaction-layer error injection fields, NAK counters, and PCIe RX ignore controls for multiple malformed or unsupported request classes.
- PCIe feature straps and capabilities: lane reversal, E2E prefix, extended format, OBFF, LTR, CCIX enable/format support, L1 PM substates, BCH ECC, hot-plug general interrupt bits, and HCNT descriptors.
- CCIX-specific controls: request attribute memory type, CCIX traffic class, non-secure message request, source/target IDs, optional header receive enable, QoS, stacked base/limit, and misc unsupported-request status.

## Control Flow

There is no executable control flow in this chunk. The apparent ordering is declarative and generated:

1. Field definitions are grouped under `//<REGISTER>` comments.
2. Each register group generally lists all `__SHIFT` definitions first.
3. The same fields are then listed as `_MASK` definitions.
4. The file proceeds sequentially through BIF port register blocks, with an explicit transition comment to `nbio_pcie0_bifp1_pciedir_p` at line 90822 and to `nbio_pcie0_bifp2_pciedir_p` at line 92359.

Runtime control flow is created only by downstream driver code that includes this header and uses the constants in read/modify/write operations.

## State And Data Model

This chunk models hardware register state, not software-owned state. Each macro describes a fixed bit location or bit range in a 32-bit register value:

- Single-bit fields use one-bit masks such as `0x00000001L`, `0x00000002L`, or high-bit masks such as `0x80000000L`.
- Multi-bit fields define packed values, for example thresholds, counters, timing selectors, lane width encodings, link speed encodings, EQ coefficients, credit counts, and IDs.
- Repeated port prefixes (`BIFP0`, `BIFP1`, `BIFP2`) indicate parallel hardware instances with largely mirrored register layouts.

The constants are compile-time values. They do not allocate memory, mutate state, or enforce read/write permissions. Any semantic distinction between read-only status, write-one-clear bits, strap-derived configuration, and writable control fields must come from the hardware specification or caller logic outside this chunk.

## Dependencies

Direct dependencies visible in the chunk are minimal:

- The C preprocessor must parse `#define` constants with `L`-suffixed integer literals.
- Consumers must include this header from driver code that knows the corresponding register addresses and accessors.
- The naming scheme depends on other generated ASIC register headers in the same AMDGPU NBIO register family. This chunk does not define base addresses, register offsets, access macros, or helper functions.

Likely downstream dependencies, inferred from the macro names:

- AMDGPU/NBIO PCIe setup, link training, ASPM/L1 substate management, bandwidth management, error handling, and debug/diagnostic paths.
- Register accessor helpers that combine `*_MASK` and `*__SHIFT` values to read or update MMIO fields.
- Port-specific code that chooses the correct `BIFP0`, `BIFP1`, or `BIFP2` macro family for the active PCIe block.

## Risks And Edge Cases

- Boundary truncation: the chunk begins after the start of `BIFP0_PCIE_LINK_MANAGEMENT_STATUS`; earlier shift definitions and earlier mask fields for that register are outside this range. It also ends before `BIFP2_PCIE_RX_CREDITS_ALLOCATED_NP` can be followed by later RX credit and downstream BIFP2 definitions.
- Generated duplication: `BIFP1` and `BIFP2` repeat many names and layouts from other ports. Manual edits or partial regeneration could create subtle inconsistencies between port instances.
- Similar suffixes: names such as `..._MASK__SHIFT` and `..._MASK_MASK` are valid generated fields for a register named `*_MASK`, but they are easy for humans and scripts to misread.
- Hardware-side semantics are not encoded. A field named `ERR_REPORTING_DIS`, `RX_IGNORE_*`, `ERROR_INJECT_*`, `LC_RESET_LINK`, or `LC_GO_TO_RECOVERY` may have significant side effects if written by caller code.
- Some fields expose test, override, or error injection paths. Misuse by downstream code can intentionally create malformed TLP/DLLP/physical-layer conditions or suppress normal error handling.
- Bitfield widths must be respected by callers. Values larger than the field width will spill unless masked before shifting.
- The `L` suffix assumes C integer sizing rules appropriate for the target build. These are conventional for this header family, but callers should avoid sign-sensitive arithmetic around masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The beginning of `BIFP0_PCIE_LINK_MANAGEMENT_STATUS` is outside this range, so the full field list for that register must be resolved from the previous chunk.
- Register offset/address definitions for all `BIFP*` registers are outside this chunk, likely in companion NBIO 7.2.0 register headers.
- The continuation of `BIFP2_PCIE_RX_CREDITS_ALLOCATED_NP` and any following BIFP2 register groups are outside this range and must be resolved from the next chunk.
- Semantic meanings of encoded values, such as link speed encodings, power-state encodings, equalization presets, SRIS modes, and threshold units, are not available here.
- Actual users of these macros are not visible in this chunk; mapping call sites requires searching AMDGPU driver code that includes this header.
