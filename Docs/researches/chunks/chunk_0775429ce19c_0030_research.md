# Chunk Research: chunk_0775429ce19c_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 71657-74080

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 register shift/mask header for AMD GPU PCIe/BIF configuration space. It defines preprocessor constants for bit shifts and bit masks, not executable C logic.

The visible content covers the tail of `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL`, the rest of the visible `VF6_1` PCIe capability/error/ARI/RTR fields, complete repeated blocks for `VF7_1` and `VF8_1`, and the beginning of `VF9_1` through the first mask of `VF9_1_PCIE_UNCORR_ERR_STATUS`. The chunk starts and ends inside register blocks, so it is not a standalone complete register-map region.

## APIs And Data Defined

- The public API is a large set of `#define` constants named as `BIF_CFG_DEV0_EPF0_VF<n>_1_<REGISTER>__<FIELD>__SHIFT` and `...__MASK`.
- `__SHIFT` macros define the bit position for a field inside the corresponding PCI/PCIe configuration register. `__MASK` macros define the bitmask after shifting.
- The line range contains 2,143 `#define` directives. The visible prefixes are `VF6_1`, `VF7_1`, `VF8_1`, and `VF9_1`; `VF7_1` and `VF8_1` are complete repeated address blocks in this chunk, while `VF6_1` and `VF9_1` are partial.
- `VF7_1` and `VF8_1` expose the standard PCI config header fields: vendor/device IDs, command/status, revision/class code, cache line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, and latency grant fields.
- PCIe capability fields include capability list linkage, PCIe capability flags, device capabilities/control/status, link capabilities/control/status, and PCIe capability 2 link/device extensions.
- MSI/MSI-X fields include capability-list IDs, MSI enable/multiple-message/64-bit/per-vector/ext-data controls, message address/data, mask/pending vectors, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- Vendor-specific capability fields expose enhanced-capability header fields, VSEC ID/revision/length, and scratch registers.
- Advanced Error Reporting fields cover uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ARI and RTR fields expose enhanced-capability linkage, ARI capability/control, routing enhanced capability, and RTR data registers.

## Control Flow

There is no runtime control flow in this chunk. It affects execution indirectly when other AMDGPU/NBIO code includes this header and uses token-pasted register names to read, write, or update bitfields in GPU PCIe configuration space.

The consuming pattern is typically:

1. A driver source file includes this `*_sh_mask.h` header and the matching NBIO offset/header definitions.
2. Register helper macros paste a register and field name into `...__SHIFT` and `...__MASK`.
3. Callers use the mask/shift pair to extract field values from MMIO/config reads or to compose masked writes.
4. The resulting operations configure or inspect PCIe virtual-function state such as command enables, link state, MSI/MSI-X programming, AER status, ARI forwarding, and routing information.

Because the chunk is pure macro data, incorrect constants change downstream control flow only by causing consumers to test or modify the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- The constants describe hardware state layout for several SR-IOV-style virtual-function configuration spaces under `DEV0_EPF0`.
- Visible writable/control state includes PCI command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), PCIe device control bits (`CORR_ERR_EN`, `NON_FATAL_ERR_EN`, `FATAL_ERR_EN`, `URR_EN`, payload/read request sizing, no-snoop, relaxed ordering, FLR), link control bits, device control 2 bits, MSI/MSI-X enables, mask vectors, ARI forwarding, and AER mask/severity controls.
- Visible status/capability state includes device/link status, link training and negotiated width/speed, MSI/MSI-X capability flags, AER error statuses, correctable error statuses, capability IDs/versions/next pointers, and reserved fields.
- Repeated `VF7_1` and `VF8_1` blocks must remain numerically identical in field layout unless the hardware specification says otherwise. Their macro prefix, not the numeric bit positions, distinguishes the virtual-function instance.
- Several fields span multiple bits, such as BAR address fields, class code bytes, payload size, link width/speed, MSI multi-message fields, MSI-X table size, VSEC length/next pointer, and AER first-error/header-log fields.

## Dependencies

- This file depends on the generated ASIC register database for NBIO 4.3.0. The comments such as `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` identify generated address blocks.
- Consumers need the matching register offset definitions for `nbio_4_3_0`; this `sh_mask` header only defines fields within registers, not register addresses.
- AMDGPU NBIO, PCIe, SR-IOV, interrupt, FLR, MSI/MSI-X, and AER handling code may depend on these symbols through register accessor macros.
- The constants mirror PCI/PCIe architectural fields, so their semantics also depend on the PCI Express specification for capability, MSI/MSI-X, AER, ARI, and RTR register behavior.
- Neighbor chunks define the previous and next pieces of the same repeated virtual-function map, including the start of `VF6_1_LINK_CNTL` before this range and the rest of `VF9_1_PCIE_UNCORR_ERR_STATUS` after this range.

## Risks And Invariants

- Exact macro names are part of the compile-time API. Token-pasting consumers will fail to compile if a prefix, register name, field name, or `__SHIFT`/`__MASK` suffix changes.
- Exact numeric masks and shifts are hardware ABI data. A one-bit error can silently enable the wrong PCIe feature, miss an error condition, program the wrong MSI/MSI-X vector field, or corrupt AER mask/severity behavior.
- Shift/mask pairs must match. For single-bit fields, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask must cover the documented field width at the shift. The chunk boundaries mean pair validation must include adjacent chunks.
- Repeated VF blocks are intentionally regular. Bulk edits or generator changes can create copy/paste-looking mistakes that compile but route a field to the wrong virtual-function prefix.
- Reserved fields, such as `DEVICE_STATUS2__RESERVED`, still define masks and shifts. Consumers must avoid treating their presence as permission to write arbitrary reserved bits.
- Error-status fields often have write-one-to-clear or hardware-owned behavior in PCIe config space. This header does not encode access policy, so read/modify/write helpers must apply hardware-specific rules elsewhere.
- `L`-suffixed constants are used for 16-bit and 32-bit masks. Consumers should use unsigned-width-safe operations when combining masks with shifted values.

## Unresolved Cross-Chunk References

- The first visible line is only `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`; the corresponding `LINK_CNTL` comment and earlier shift/mask definitions are in the previous chunk.
- The chunk begins after the start of the `VF6_1` address block, so the full `VF6_1` PCI config header fields are outside this range.
- The chunk ends at `BIF_CFG_DEV0_EPF0_VF9_1_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`; the remaining masks for that status register and the following `VF9_1` AER mask/severity/correctable/log/ARI/RTR fields are in the next chunk.
- Register offsets, base indices, include guards, and any higher-level accessor macros are outside this slice and must be resolved from neighboring generated headers and AMDGPU source files.
- The generator input that proves whether all VF instances should be identical is not visible here; this report infers repetition from the generated macro pattern in the requested lines.
