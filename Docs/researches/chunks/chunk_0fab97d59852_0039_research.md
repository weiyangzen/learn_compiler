# Chunk Research: chunk_0fab97d59852_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 92704-95025

## Scope

This chunk is a generated-style slice of the NBIO 7.2.0 shift/mask header. It defines C preprocessor constants for PCIe/NBIO BIF port field layouts; there are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in this range.

The range contains 2,186 `#define` lines: 1,097 `__SHIFT` constants and 1,089 `_MASK` constants. The symbols are grouped by 133 visible `BIF*` register comments plus one visible address-block marker. The chunk covers the tail of the `BIFP2` PCIe port field set, then starts the `nbio_pcie0_bifp3_pciedir_p` address block and continues through the first part of the `BIFP3` PCIe port field set. It starts at `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL` and ends inside `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

## APIs And Data Defined

This header exports register field layout macros consumed by AMDGPU/NBIO PCIe code:

- `BIFP[23]_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register.
- `BIFP[23]_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major visible `BIFP2` register families:

- Completion RX credit allocation for `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`, with data/header credit fields.
- PCIe physical-layer and transaction-layer error injection controls, including lane/framing/SKP/LFSR/deskew/8b10b/sync-header faults and flow-control, replay, DLLP, TLP, ECRC, malformed TLP, unexpected completion, completer-abort, and timeout injection fields.
- NAK and LTR observation fields, including received/generated NAK counters and captured snoop/non-snoop LTR threshold value/scale/requester fields.
- AER private surprise-down mask/trigger fields.
- Link controller configuration and status fields: `LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, `LC_CNTL2` through `LC_CNTL12`, link-management status/mask/control registers, CDR control, lane control, bandwidth-change control, L1 PM substate registers, fine-grain clock gate overrides, and save/restore registers.
- Equalization and link-training coefficient fields: force coefficient, best EQ settings, force EQ request coefficients, and second coefficient blocks.
- Strap and sideband control fields: `STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, BCH ECC control, HPGI private/public fields, HCNT descriptor, performance count controls, and port ordering.

Major visible `BIFP3` register families:

- The address-block marker `nbio_pcie0_bifp3_pciedir_p`, then scratch/reserved/port-control fields.
- TX path controls: requester ID, vendor-specific payload/send bits, outstanding request controls, transmit sequence/replay/ACK-latency/NOP DLLP fields, skid-credit override, advertised/init credits for posted/non-posted/completion traffic, credit status bits, FCU thresholds, and CCIX transmit/stacked-address/status fields.
- Flow-control and lane-status readback: VC0/VC1 posted, non-posted, and completion credit fields plus physical lane reversal/link-width status.
- RX path controls: error control fields, RX controller behavior, expected sequence number, vendor-specific status/data, PASID/request ignore controls, and allocated RX credits for posted/non-posted/completion traffic.
- BIFP3 repeats the same physical/transaction error-injection, NAK/LTR, AER private, and link-controller families seen for BIFP2. In this chunk the repeated BIFP3 link-controller block reaches `BIFP3_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP3_PCIE_LINK_MANAGEMENT_MASK`, and the beginning of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

## Control Flow

There is no runtime control flow. This chunk has no calls, branches, loops, callbacks, locks, or inline helper logic. The only ordering is the generated register-map order:

1. Finish the BIFP2 receive/error/link-control/strap/debug/save-restore field definitions.
2. Enter the BIFP3 PCIe address block.
3. Define BIFP3 TX, credit, CCIX, flow-control, RX, error-injection, and link-controller field definitions.
4. Stop partway through `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`.

Actual sequencing for programming link speed, changing width, injecting errors, reading status, clearing interrupts, or managing power states is implemented in consumers that combine these constants with register offsets and MMIO/register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver structures, touch hardware, register callbacks, or alter build configuration.

The constants indirectly describe hardware state when used by consumers. Incorrect shifts or masks here could cause callers to read or write the wrong bits in PCIe port registers, affecting link reset, L0s/L1/L23 power behavior, ASPM and L1 substate handling, link width/speed renegotiation, FTS/EIEOS timing, equalization coefficients, CDR settings, credit accounting, NAK/LTR status reporting, AER surprise-down behavior, CCIX routing/status, and deliberate error injection.

The visible masks are 32-bit values with `L` suffixes. Multi-bit fields include counters, credit counts, LTR threshold values/scales, link width/speed encodings, LC state history, equalization coefficients, CDR timing, strap values, bandwidth thresholds, requester IDs, CCIX IDs, and flow-control credit values. Single-bit fields largely model enables, disables, status flags, clear/force bits, override bits, and error flags.

## Dependencies

Visible and inferred dependencies:

- Matching register address definitions are expected in the corresponding NBIO 7.2.0 offset header; this file slice only defines field positions and masks.
- Consumers depend on AMD register-access macros that pair address symbols with `__SHIFT` and `_MASK` definitions for read-modify-write operations.
- The symbol namespace must stay synchronized with generated ASIC register metadata. This chunk alone does not describe reset defaults, access permissions, write-one-to-clear behavior, polling requirements, or silicon side effects.
- BIFP2 and BIFP3 register groups are structurally similar, so consumer code may rely on repeated field names across port instances. The BIFP3 block also includes TX/RX/CCIX and flow-control registers whose BIFP2 counterparts are mostly outside this chunk.
- PCIe link-management, power-management, error-handling, diagnostics, and performance/debug code may consume these definitions directly or through generated register wrappers.

## Risks And Invariants

- Boundary risk: the chunk begins at `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`; adjacent BIFP2 RX allocated posted/non-posted credit definitions are immediately before the range.
- Boundary risk: the chunk ends inside `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`. It includes all 14 visible shift fields for that register but only the first 6 masks; the remaining masks and subsequent BIFP3 strap/link-power fields are in the next chunk.
- The shift/mask count mismatch in this range is explained by the end boundary cutting through `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`. Any automated pair validation must include the following chunk.
- Register names with `MASK` as part of the field name produce symbols like `BIFP3_PCIE_LINK_MANAGEMENT_MASK__LINK_SPEED_UPDATE_MASK_MASK`; consumers must distinguish the register/field name from the trailing mask suffix.
- Error-injection fields are intentionally hazardous: using physical or transaction injection masks outside diagnostics can create link errors, malformed traffic, completion failures, or timeout behavior.
- Link-controller fields affect reset, retraining, ASPM/L1 behavior, speed changes, lane-width changes, FTS counts, equalization, and receiver idle gating. Wrong field layouts can produce intermittent link instability rather than an obvious compile-time failure.
- Credit and flow-control fields have separate posted, non-posted, completion, header, data, VC0, and VC1 variants. Mixing similarly named fields can corrupt diagnostics or credit programming.
- Strap and override fields should be treated as hardware-contract data. Writing reserved or strap-derived bits without hardware guidance can desynchronize firmware, hardware defaults, and driver expectations.

## Unresolved Cross-Chunk References

- The BIFP2 TX/RX register families before `BIFP2_PCIE_RX_CREDITS_ALLOCATED_CPL`, including posted/non-posted RX credit allocation and earlier RX control fields, are in the previous chunk.
- The rest of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL` is in the next chunk, beginning with the remaining masks after `BIFP3_PCIE_LINK_MANAGEMENT_CNTL__SPC_MODE_MASK`.
- BIFP3 strap, L1 PM substate, HPGI/performance/debug, clock-gating, later `LC_CNTL8` through `LC_CNTL12`, and save/restore definitions are not visible here but likely mirror the BIFP2 tail shown in this range.
- The matching register offsets, access semantics, reset values, and any required ordering between link-control writes are outside this header slice.
- Consumer code must resolve which fields are read-only status, write-one-to-clear status, destructive controls, or sticky strap values; this chunk only supplies bit positions.
