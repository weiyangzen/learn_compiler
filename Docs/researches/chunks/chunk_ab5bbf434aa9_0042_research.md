# Chunk Research: chunk_ab5bbf434aa9_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 101017-103437

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains C preprocessor constants and register grouping comments only; there are no functions, structs, enums, branches, loops, include directives, or local preprocessor conditionals in the requested range.

The visible API is the set of `BIF_CFG_DEV0_EPF0_VF*_1_*__SHIFT` and `BIF_CFG_DEV0_EPF0_VF*_1_*_MASK` macros for PCI configuration-space fields exposed through NBIO/BIF virtual-function config blocks. The range contains 2,144 visible `#define` lines, with 1,067 shift macros and 1,077 mask macros, plus 268 register comments and 3 visible address-block comments.

The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, containing only the tail mask definitions for that register. It then covers the rest of VF3's PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field definitions. It fully covers the generated blocks for VF4 and VF5. It covers VF6 from `VENDOR_ID` through `PCIE_UNCORR_ERR_STATUS`, then ends on the comment for `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK` before that register's field macros.

## APIs And Data Defined

Each macro is a compile-time bitfield definition:

- `REGISTER__FIELD__SHIFT` gives the low-bit position of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field.

The visible virtual-function prefixes are:

- `BIF_CFG_DEV0_EPF0_VF3_1`: tail of `DEVICE_CNTL`, then `DEVICE_STATUS` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF4_1`: complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF5_1`: complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF6_1`: block from `VENDOR_ID` through `PCIE_UNCORR_ERR_STATUS`, with only the next register comment visible at the end.

Major register families represented in the chunk include:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class/prog-interface, cache line, latency, header type, BIST, BARs, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list, PCIe capability register, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X capability fields: MSI capability list, message control, address/data, mask/pending registers, 64-bit variants, MSI-X capability list, message control, table, and PBA fields.
- Vendor-specific capability fields: enhanced capability list, vendor-specific header, and scratch registers.
- Advanced Error Reporting fields: AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability list, capability, and control registers for address translation services and alternative routing-ID interpretation.

Most VF4 and VF5 register layouts repeat the same field names and bit positions as the corresponding VF3 and VF6 portions. This repetition is part of the public macro namespace; consumers refer to the exact VF number in the token name.

## Control Flow

There is no runtime control flow in this chunk. Runtime behavior arises only when other AMDGPU code includes this header and uses these macros through register access helpers.

The typical external flow is:

1. Driver code includes `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. Register helper macros or hand-written bit operations select a `BIF_CFG_DEV0_EPF0_VF*_1_*` register field.
3. The helper applies the visible mask and shift when composing or decoding an NBIO/BIF PCI config register value.
4. Hardware-visible state changes in the selected virtual-function PCI/PCIe configuration register.

Because the constants are preprocessor symbols, wrong masks or shifts usually compile successfully and fail as incorrect hardware programming or incorrect status decoding.

## State And Data Effects

The chunk itself stores no mutable software state and performs no reads or writes. It describes mutable hardware register state for NBIO/BIF PCI config views of SR-IOV-style virtual functions.

The represented hardware state includes:

- PCI command/status controls such as I/O, memory, bus master, parity/error response, interrupt disable, and status/error reporting bits.
- PCIe device and link controls such as max payload size, max read request size, relaxed ordering, no-snoop, FLR initiation, ASPM/power management, retrain/link disable, common clock, link bandwidth interrupts, target link speed, compliance, and deemphasis fields.
- PCIe device/link status such as correctable/non-fatal/fatal errors, transactions pending, current link speed, negotiated width, link training, data-link active, and bandwidth-management status.
- MSI/MSI-X programming state: enable bits, multiple-message capability/enablement, 64-bit support, per-vector masking capability, message address/data, mask/pending bits, table size, function mask, table BIR/offset, and PBA BIR/offset.
- AER state: uncorrectable/correctable error status, mask, severity, ECRC capability/enables, first error pointer, multiple header recording, header/TLP-prefix logs, and capability-list next pointers.
- ATS and ARI capability/control state: invalidate queue depth, page-aligned/global invalidate support, ATC enable, STU, ARI function group support, next function number, and function group controls.

Names containing `STATUS`, `CAP`, `SUPPORTED`, `DEFAULT`, `PENDING`, or log fields are likely readback/capability/status surfaces by convention. Names containing `CNTL`, `EN`, `MASK`, `REQUEST`, `INITIATE`, `DIS`, or `CLR` are likely writable controls or masks. This header does not encode read/write permissions, reset values, write-one-to-clear behavior, required delays, or sequencing constraints.

## Dependencies

- The file-level include guard is `_nbio_2_3_SH_MASK_HEADER`, outside this chunk.
- Direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The masks and shifts depend on matching generated register address/default headers for the same ASIC namespace, notably `nbio_2_3_offset.h` and `nbio_2_3_default.h`.
- Register access depends on AMDGPU/SOC15/NBIO helpers outside this chunk, such as MMIO/SMN read-modify-write helpers and token-pasting field helpers.
- Similar VF config-field names appear in other generated NBIO headers. Consumers must use the NBIO 2.3 offset/default/sh-mask set consistently rather than mixing generations.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask drift can silently read or write the wrong PCI config bit.
- The chunk is generated and highly repetitive. Manual edits to one VF block may accidentally diverge VF3/VF4/VF5/VF6 layouts that are expected to stay structurally identical.
- Many fields are PCIe capability or AER fields with architectural side effects. Confusing status, mask, severity, and control registers can hide errors, misclassify errors, or leave error reporting stuck.
- `DEVICE_CNTL` fields include `INITIATE_FLR`; writing this bit has reset implications and cannot be treated as an ordinary sticky software flag.
- Link control fields such as retrain, disable, target speed, compliance, ASPM, and autonomous width/speed controls likely require hardware sequencing not represented by these constants.
- MSI/MSI-X address, data, mask, pending, table, and PBA fields are security- and interrupt-routing-sensitive. Wrong field packing can misroute interrupts or expose stale pending state.
- Capability-list `NEXT_PTR` fields and enhanced-capability `NEXT_PTR` fields are part of PCI config-space traversal. Incorrect masks can corrupt capability walking in consumers or diagnostics.
- The exact generated token spelling is part of the API. Odd-looking names such as `DRS_SUPPORTEDRESERVED`, doubled `*_MASK_MASK` fields, and VF-specific prefixes should not be normalized casually.
- Boundary-local completeness checks will report false positives because the line range starts and ends inside register definitions.

## Unresolved Cross-Chunk References

- Lines before 101017 contain the comment and all shift macros for `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, plus the first two mask macros. This chunk starts at `FATAL_ERR_EN_MASK`, so the complete VF3 device-control definition requires the previous chunk.
- The earlier VF3 standard PCI header and `DEVICE_CAP` definitions are outside this range; this chunk cannot by itself describe the full VF3 config block.
- Lines after 103437 contain the actual `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK` shift and mask macros, then VF6 AER severity/correctable/log/ATS/ARI definitions. The current range includes only the register comment for that next group.
- Absolute register addresses, base indices, reset defaults, and access attributes are not present in this sh/mask chunk. They require the paired NBIO 2.3 offset/default headers or hardware register database.
- Runtime consumers and sequencing for FLR, link retraining, MSI/MSI-X programming, AER handling, ATS, and ARI are outside this chunk and cannot be proven from these macros alone.
