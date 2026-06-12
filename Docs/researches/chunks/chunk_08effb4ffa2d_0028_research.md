# Chunk Research: chunk_08effb4ffa2d_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 66234-68567

## Scope

This chunk is a generated-style slice of the NBIO 7.0 register shift/mask header. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The visible content defines PCIe/NBIO bitfield `__SHIFT` and `_MASK` macros for BIFP0, BIFP1, and BIFP2 PCIe port register blocks. The chunk starts in the middle of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, contains the remainder of the BIFP0 PCIe link-control and management region, contains a complete `addressBlock: nbio_pcie0_bifp1_pciedir_p`, and then starts `addressBlock: nbio_pcie0_bifp2_pciedir_p` through the beginning of `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`.

Within the requested line range there are 2,183 `#define` lines: 1,091 shift macros and 1,092 mask macros across 146 visible register-name prefixes. The one-extra mask count is a boundary artifact: the range begins with trailing masks from a previous register block and ends with early shifts from the next register block.

## APIs And Data Defined

The API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field, usually with an `L` suffix.
- Register-block comments such as `//BIFP1_PCIE_LC_SPEED_CNTL` group the following field macros by hardware register.

Visible BIFP0 coverage includes:

- Tail of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`, with physical-layer error-injection masks for loopback underflow/overflow, deskew, 8b10b disparity/decode, SKP ordered-set, invalid ordered-set identifier, and bad sync header.
- Transaction-layer error injection, NAK counters, captured LTR interrupt/status and threshold values.
- PCIe link-control and training registers: `BIFP0_PCIE_LC_CNTL`, `BIFP0_PCIE_LC_TRAINING_CNTL`, `BIFP0_PCIE_LC_LINK_WIDTH_CNTL`, `BIFP0_PCIE_LC_N_FTS_CNTL`, and `BIFP0_PCIE_LC_SPEED_CNTL`.
- Link-state debug/status fields `BIFP0_PCIE_LC_STATE0` through `BIFP0_PCIE_LC_STATE5`.
- Link management controls/status/masks, link-control extensions `LC_CNTL2` through `LC_CNTL7`, bandwidth-change, CDR, lane control, equalization coefficient controls, L1 PM substates, strap registers, BCH ECC, HPGI, HCNT descriptor, and TXCLK performance-count control.

Visible BIFP1 coverage is a full repeated PCIe directory block:

- Port and TX controls: `BIFP1_PCIEP_PORT_CNTL`, `BIFP1_PCIE_TX_CNTL`, requester ID, vendor-specific TX data, outstanding non-posted request controls, sequence/replay state, ACK latency, advertised/init TX credits, TX credit status, and FCU thresholds.
- RX and flow-control controls: port lane status, posted/non-posted/completion flow-control credit registers, `BIFP1_PCIE_ERR_CNTL`, `BIFP1_PCIE_RX_CNTL`, expected sequence number, vendor-specific RX data/status, root-complex PASID-related unsupported-request filters in `BIFP1_PCIE_RX_CNTL3`, and allocated RX credits for P/NP/CPL classes.
- Error injection and counters: physical-layer and transaction-layer error-injection fields, NAK counters, captured LTR interrupt/status and LTR threshold values.
- Link controller fields: `LC_CNTL`, training, link width, N_FTS, speed, state0-state5, management control/status/mask, CDR/lane/bandwidth controls, equalization controls, L1 PM substates, strap controls, BCH ECC, HPGI, HCNT descriptor, and TXCLK performance-count fields.

Visible BIFP2 coverage begins the next repeated PCIe directory block:

- Reserved/scratch and port/TX controls through requester ID, vendor TX data, outstanding request controls, sequence/replay/ACK latency, advertised/init TX credits, TX credit status, FCU thresholds, lane status, flow-control credits, error control, RX control, expected sequence number, vendor RX data/status, `RX_CNTL3`, allocated RX credits, full physical-layer error-injection fields, and the first seven shift fields of transaction-layer error injection.
- The chunk stops at `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION__ERROR_INJECT_TL_MALFORMED_TLP__SHIFT`; the remaining fields and all masks for this register are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata.

The consuming flow is indirect:

1. NBIO 7.0 code includes `nbio_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and related generated headers.
2. Driver code uses register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
3. The helper macros combine a register offset macro from the matching offset/SMN headers with a field mask and shift from this header.
4. Reads, writes, field extraction, and field insertion then operate on PCIe/NBIO hardware registers.

This chunk can affect runtime behavior only through the consumers that use these constants. A bad shift or mask can cause a later read-modify-write path to preserve, clear, set, or decode the wrong bits.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware reads or writes.

State affected by consumers includes:

- PCIe link training, link reset, link width negotiation, reconfiguration, dynamic lane power state, L0s/L1/L23 entry and exit behavior, ASPM/L1 PM substates, N_FTS transmission, and speed-change sequencing.
- TX/RX PCIe protocol state: requester IDs, outstanding NP requests, transmit sequence/replay state, ACK latency, posted/non-posted/completion credits, RX completion timeout policy, PASID/root-complex unsupported-request handling, TPH disable, and flow-control initialization.
- Error handling and diagnostics: AER header logging controls, ECRC/LCRC generation/drop behavior, poisoned advisory behavior, RX ignore masks, credit error/status bits, NAK counters, BCH ECC, HPGI status, link-management interrupts, and error-injection registers.
- Latency tolerance reporting: captured LTR interrupt masks/status and snoop/non-snoop threshold values.
- Performance counters: visible TXCLK performance control/count fields and overflow/upper counter fields.

Many fields are control/status or debug/test fields. Several visible masks are all-high-bit fields such as `0x80000000L`, so signedness and 32-bit width assumptions in consumers matter even though the macros use long constants.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c` includes `nbio/nbio_7_0_sh_mask.h` together with `nbio_7_0_default.h`, `nbio_7_0_offset.h`, and `nbio_7_0_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c` includes this header and uses PCIe/NBIO register helpers for SOC15 devices.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h` also includes this header, making these NBIO 7.0 masks available to power-management code.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies register offset macros for the register names whose fields are defined here.
- The matching default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`; visible default macros exist for registers in this chunk, including `smnBIFP0_PCIEP_ERROR_INJECT_PHYSICAL_DEFAULT`, `smnBIFP1_PCIEP_PORT_CNTL_DEFAULT`, `smnBIFP1_PCIE_LC_SPEED_CNTL_DEFAULT`, and `smnBIFP2_PCIEP_ERROR_INJECT_TRANSACTION_DEFAULT`.
- Higher-level dependencies include SOC15 base-address metadata and AMDGPU register helper macros. This chunk supplies bitfield layout, not absolute register addresses or access ordering.
- Neighbor ASIC headers such as `nbio_7_2_0_sh_mask.h` define similar BIFP fields but are not interchangeable. For example, later NBIO variants add Gen4 speed bits and shift several `PCIE_LC_SPEED_CNTL` fields.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Any numeric change to a `__SHIFT` or `_MASK` macro can silently corrupt hardware register programming while preserving C compilation.
- Shift/mask pairs must stay aligned. Consumers commonly use token-pasting helpers that assume the macro spelling and register/field names match exactly.
- The BIFP0, BIFP1, and BIFP2 blocks are highly repetitive. Copying a field from one instance to another with the wrong prefix or wrong bit position would compile but target the wrong PCIe port semantics.
- Boundary risk: the first eight lines are masks for `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL`; their corresponding early shifts and masks are before line 66234.
- Boundary risk: the final visible register, `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION`, is incomplete. Only shift fields through malformed TLP are present in this chunk; later shifts and all masks follow after line 68567.
- Several fields control destructive or disruptive hardware behavior, including link reset, speed-change initiation, lane reconfiguration, error injection, LCRC/ECRC generation, slave-buffer halt reset, and RX ignore masks. Incorrect use can cause link instability, hidden protocol errors, or misleading diagnostics.
- Status and control fields share registers in many blocks. Read-modify-write consumers must preserve unrelated bits, especially in link management, error control, RX control, and performance counter registers.
- Some visible fields are reserved-looking gaps or multi-bit enumerations rather than booleans. Validators should derive field width from masks, not infer it from naming.
- The macro namespace is global after inclusion. Including incompatible ASIC-generation headers in the same translation unit can create redefinition hazards or cause consumers to use a field layout from the wrong NBIO generation.

## Unresolved Cross-Chunk References

- The beginning of `BIFP0_PCIEP_ERROR_INJECT_PHYSICAL` is before this chunk, including the comment header and the earlier physical-layer error-injection shifts/masks.
- The remainder of `BIFP2_PCIEP_ERROR_INJECT_TRANSACTION` is after this chunk, including shifts for unexpected completion, completer abort, and completion timeout, plus all transaction-layer error-injection masks.
- The rest of the BIFP2 PCIe link-control/link-management block follows later in the file and is needed to compare BIFP2 fully against BIFP0/BIFP1.
- File-level license, include guard, earlier NBIO field blocks, later NBIO field blocks, and the closing `#endif` are outside the requested range.
- Absolute register addresses and base indexes require `nbio_7_0_offset.h` or `nbio_7_0_smn.h`; this chunk only defines bit positions and masks.
- Runtime sequencing, polling loops, locking, and hardware errata handling live in AMDGPU/NBIO/PM consumer code and hardware documentation, not in this macro-only slice.
