# Chunk Research: chunk_5f250268d8e8_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 9851-12326

## Scope

This chunk is a mid-file slice of the generated NBIO 2.3 shift/mask header. It defines C preprocessor constants for register field shifts and masks, not executable code. The visible range covers the tail of `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL`, the rest of the `BIF_CFG_DEV0_EPF2_0` PCI configuration bitfields from device status through TPH steering table entry 63, a complete `BIF_CFG_DEV0_EPF3_0` PCI configuration bitfield block through its TPH steering table entry 63, and the start of the `nbio_nbif0_syshub_mmreg_syshubdirect` block through part of `SYSHUB_TRANS_IDLE_SOCCLK`.

The range contains 2,121 visible `#define` lines: 1,069 `__SHIFT` macros and 1,052 `_MASK` macros. It has no function definitions, structs, enums, inline helpers, include directives, or include-guard boundaries.

## APIs And Data Defined

The public API surface is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants to extract, test, clear, and compose bitfields after reading or before writing the corresponding MMIO or PCI configuration register.

The first section continues `BIF_CFG_DEV0_EPF2_0`, beginning with the final masks for `DEVICE_CNTL`. Visible EPF2 register groups include:

- PCIe device/link capability and control registers: `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability registers: capability list pointers, message control, address/data registers, mask and pending bits, table location, and PBA location.
- SATA capability and indexed-data-pair registers.
- PCIe vendor-specific and advanced error reporting fields, including uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Enhanced capability blocks for resizable BAR-like BAR capabilities/control, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester state.
- `BIF_CFG_DEV0_EPF2_0_PCIE_TPH_ST_TABLE_0` through `_63`, each exposing lower and upper 8-bit steering-tag entries.

The second section starts at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and defines the same style of field API for `BIF_CFG_DEV0_EPF3_0`. It includes the conventional PCI configuration header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, ROM base, capability pointer, interrupt/min/max latency fields), vendor and power-management capability registers, PCIe device/link capability and control registers, MSI/MSI-X, SATA, AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table bitfields.

The final visible section starts at `// addressBlock: nbio_nbif0_syshub_mmreg_syshubdirect`. It defines SYSHUB SOCCLK power/clock-control fields:

- `SYSHUB_DS_CTRL_SOCCLK` for host client, DMA client, and global SYSHUB SOCCLK deep-sleep allows/enables.
- `SYSHUB_DS_CTRL2_SOCCLK` for the deep-sleep timer.
- `SYSHUB_BGEN_ENHANCEMENT_BYPASS_EN_SOCCLK` and `SYSHUB_BGEN_ENHANCEMENT_IMM_EN_SOCCLK` for HST/DMA bgen bypass and immediate-enable bits.
- The first part of `SYSHUB_TRANS_IDLE_SOCCLK`, with shift macros for VF0 through VF30 and PF transaction-idle bits plus masks for VF0 through VF9 visible inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants.

The typical consumer flow is:

1. A driver source includes the matching NBIO offset header and this shift/mask header.
2. Code reads or prepares a register value through AMDGPU/NBIO register access helpers.
3. A field is extracted with a mask and shift, or a new field value is shifted and masked into a register word.
4. The resulting word is written back to PCI configuration, indirect NBIO, or MMIO address space depending on the register family.

The chunk indirectly affects control flow because feature detection and hardware programming can branch on fields defined here, such as PCIe link speed/width, error status bits, MSI/MSI-X enablement, ACS/PASID/ARI capability bits, TPH requester state, DPA substate state, and SYSHUB idle/deep-sleep state.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware state layout.

State interpreted or controlled by consumers includes:

- PCI/PCIe command and status state for EPF3, including memory access, bus mastering, SERR, interrupt disable, target/master abort, parity, and capability-list state.
- PCIe device/link capability, negotiated link, link training, ASPM/power-management, completion timeout, LTR, OBFF, emergency power reduction, ten-bit tag, and FLR-related state across EPF2 and EPF3.
- MSI/MSI-X message routing state, including enable bits, table size, function mask, table offset/BIR, and PBA offset/BIR.
- Advanced error reporting state, including uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and prefix logs.
- PCIe enhanced capability state for BAR sizing/control, power budget data, DPA substates, ACS controls, PASID enablement, ARI function groups, TPH requester controls, and TPH steering entries.
- SYSHUB clock/power state, including SOCCLK deep-sleep controls, bgen behavior, and transaction-idle indicators for virtual functions and the physical function.

Field width is encoded only by mask values; no type system enforces it. Most registers are 16-bit or 32-bit layouts, and the literal suffix `L` is used throughout the generated constants.

## Dependencies

- This file depends conceptually on the companion NBIO 2.3 offset/address header for the actual register offsets. This chunk only defines field layout, not where registers live.
- Consumers depend on AMDGPU/NBIO register access helpers and token-pasting macros that combine register names with `__SHIFT` and `_MASK` suffixes.
- The EPF2/EPF3 PCI configuration fields mirror PCI/PCIe architectural capabilities: PCI command/status, PCIe capability, MSI/MSI-X, AER, ACS, PASID, ARI, TPH, DPA, and power-budgeting semantics. Correct interpretation requires the PCIe spec-level meaning of those fields plus ASIC-specific register access paths.
- The SYSHUB fields depend on NBIO/SYSHUB power-management code that understands SOCCLK deep-sleep, bgen, transaction-idle, VF/PF indexing, and clock-gating sequencing.
- Neighbor generated blocks in this same header define similar field layouts for other endpoint functions, ports, physical functions, and virtual functions. The repeated naming pattern is part of the generated macro contract.

## Risks And Invariants

- The primary invariant is generated hardware-register fidelity. A single wrong shift or mask can make the driver read the wrong status bit or write unrelated control bits.
- Shift and mask pairs must stay synchronized. For example, a field shifted by `0x10` must have a mask covering the same bit positions; this header has no local validation logic.
- Token-pasting consumers require exact names. Renaming `BIF_CFG_DEV0_EPF3_0_PCIE_ACS_CNTL__SOURCE_VALIDATION_EN_MASK` or changing the EPF/function suffix would break compile-time references even if the value were unchanged.
- EPF2 and EPF3 blocks are highly repetitive but not interchangeable. Copying a constant between endpoint-function prefixes would compile if the consumer name also changed, but could target the wrong PCI function's configuration space.
- Some macro names naturally contain repeated words such as `MASK_MASK` for fields whose hardware field name itself includes `MASK`. These are generated names, not obvious duplicates to simplify.
- This requested range starts after the `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` comment and its shift definitions, so chunk-local analysis sees only the tail masks for that register.
- This requested range ends before all `SYSHUB_TRANS_IDLE_SOCCLK` masks and the following SYSHUB registers. Chunk-local completeness checks must treat that register as split across chunks.

## Unresolved Cross-Chunk References

- Lines before 9851 contain the start of `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL`, including its register comment and shift definitions for fields whose masks begin this chunk.
- Earlier chunks define the opening of `nbio_2_3_sh_mask.h`, other NBIO address blocks, prior endpoint-function field groups, and likely the matching include guard context.
- Lines after 12326 contain the remaining `SYSHUB_TRANS_IDLE_SOCCLK` masks for VF10 through VF30 and PF, followed by additional SYSHUB registers such as timers, clock-gating controls, doorbell reset, scratch, and later blocks.
- Register offsets, base indexes, and address-space selection are outside this chunk; they must be resolved from companion offset/base headers and consumer register-access macros.
- Actual call sites that interpret or program these fields are outside the chunk, so access ordering, read-modify-write rules, write-one-to-clear behavior, and reset-time sequencing cannot be proven from this slice alone.
