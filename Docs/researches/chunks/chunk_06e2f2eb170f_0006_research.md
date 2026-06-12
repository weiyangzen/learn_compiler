# Chunk Research: chunk_06e2f2eb170f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 12185-14606

## Scope

This chunk is part of a generated AMD NBIO 7.4 ASIC register field mask/shift header. It contains C preprocessor constants only: no functions, structs, inline helpers, runtime branches, or executable statements.

The range covers PCI/PCIe configuration-space field definitions for SR-IOV-style virtual functions under `BIF_CFG_DEV0_EPF0_VF*_0`. It starts in the middle of the `VF5` PCIe link capability block, completes the remainder of `VF5`, contains complete `VF6` and `VF7` blocks, and continues through most of `VF8` until the `PCIE_CORR_ERR_STATUS` masks. The chunk ends before the final masks for `VF8_0_PCIE_CORR_ERR_STATUS` and before later `VF8` AER/ATS/ARI definitions.

Within this line range there are 2,142 `#define` lines: 1,068 `__SHIFT` macros and 1,074 `_MASK` macros. The visible virtual-function macro distribution is roughly:

- `BIF_CFG_DEV0_EPF0_VF5_0`: 472 definitions, beginning with the tail of `LINK_CAP` and then covering downstream PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF6_0`: 681 definitions, a complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF7_0`: 681 definitions, a complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF8_0`: 579 definitions, a partial block from `VENDOR_ID` through part of `PCIE_CORR_ERR_STATUS`.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and other generated register tables. Each register field normally has a pair of constants:

- `...__FIELD__SHIFT`: bit position used before masking or after extraction.
- `...__FIELD_MASK`: bit mask for the field in the register value.

The chunk does not define register offsets; it defines bitfield layout for registers whose addresses are defined in corresponding offset headers. Consumers include this header and combine these masks/shifts with register read/modify/write helpers.

The `VF5` portion starts at line 12185 with the last `LINK_CAP` masks visible in this range: L0s/L1 exit latency, clock power management, surprise-down error reporting, data-link active reporting, bandwidth notification, ASPM optionality compliance, and port number. The earlier `LINK_CAP` comment and shift fields are outside the chunk.

The remainder of `VF5` covers:

- PCIe link control/status: power management control, read completion boundary, link disable/retrain, common clock, extended sync, clock power management, autonomous width/speed disable, link bandwidth interrupt enable/status, current speed, negotiated width, training, slot clock, and data-link active.
- PCIe device/link capability version 2: completion timeout ranges, ARI, atomic operations, CAS128, IDO, LTR, TPH, ten-bit tags, OBFF, end-to-end TLP prefix support, emergency power reduction, supported link speeds, crosslink support, retimer presence, equalization phases, and downstream component presence.
- Slot capability/control/status version 2 placeholder fields, all modeled as reserved masks.
- MSI and MSI-X capability structures: capability list IDs/next pointers, MSI enable/multiple-message fields, 64-bit and per-vector mask support, MSI message address/data, mask/pending vectors, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- PCIe vendor-specific enhanced capability structures: capability ID/version/next pointer, VSEC ID/revision/length, and two scratch registers.
- Advanced Error Reporting: enhanced capability header, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control flags, header log registers, and TLP prefix log registers.
- ATS and ARI enhanced capabilities: capability list IDs, versions, next pointers, ATS invalidate-queue depth/alignment and enable/STU fields, and ARI next-function/group controls.

The `VF6` block begins at line 12659 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp` and is complete inside the chunk. It covers the standard PCI configuration header plus the same PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI families described for `VF5`. The standard PCI header definitions include vendor/device ID, command/status bits, revision/programming interface/subclass/base class, cache line/latency/header/BIST, BARs 1-6, adapter ID, ROM base address, capability pointer, interrupt line, and interrupt pin.

The `VF7` block begins at line 13343 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` and is also complete inside the chunk. It mirrors the `VF6` field layout with the `VF7` macro prefix.

The `VF8` block begins at line 14027 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`. It mirrors the beginning and middle of `VF6`/`VF7`, covering the standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific capability, AER uncorrectable status/mask/severity, and the start of correctable error status. The chunk ends at the `ADVISORY_NONFATAL_ERR_STATUS_MASK` line for `VF8_0_PCIE_CORR_ERR_STATUS`, leaving the rest of that register and later `VF8` capability blocks to the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The effective structure is declarative:

1. Optional `addressBlock` comments identify each VF configuration-space block.
2. A register-name comment introduces a logical PCI/PCIe register.
3. One or more `__SHIFT` macros define field bit positions.
4. Matching `_MASK` macros define the field masks.
5. The same register-family template is repeated across virtual-function prefixes.

The only ordering dependency is textual/preprocessor visibility. Consumers must include this header before using the names. There is no initialization sequence or state transition encoded here, though some fields represent hardware controls that have runtime effects when used by register write code elsewhere.

## State

The chunk contributes global compile-time preprocessor state. Important encoded state includes:

- PCI command state fields such as `IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `PARITY_ERROR_RESPONSE`, `SERR_EN`, and `INT_DIS`.
- PCI status fields such as interrupt status, capability list presence, 66 MHz capability, fast back-to-back capability, master data parity error, device select timing, target/master abort status, signaled system error, and detected parity error.
- PCIe device control/status fields such as correctable/non-fatal/fatal/unsupported-request error enables and detected status bits, relaxed ordering, max payload/read request size, no-snoop, auxiliary power, phantom functions, extended tags, FLR, and transaction pending.
- PCIe link capability/control/status fields such as supported speed/width, ASPM and latency capabilities, retrain/link-disable controls, common clock, autonomous width/speed disable, current speed, negotiated width, link training, slot clock, and data-link active state.
- PCIe 2.0+ feature fields: completion timeout, ARI forwarding, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, TLP prefixes, emergency power reduction, supported speed vectors, retimer presence, equalization status, and downstream component presence.
- Interrupt configuration state through MSI/MSI-X enable, table size, function mask, vector mask/pending, message address, and data fields.
- AER state through uncorrectable/correctable status, mask, severity, first error pointer, ECRC generation/check controls, multiple-header recording, TLP prefix logging, and completion timeout prefix/header-log overflow flags.
- ATS/ARI state through invalidate-queue depth/alignment, STU, ATS enable, next function number, and ARI function group controls.

All of this state is represented as numeric constants, not as storage. The mutable hardware state exists in the PCIe configuration registers addressed elsewhere; these macros only describe how to extract or update fields.

## Dependencies

This chunk depends on surrounding generated-header conventions:

- The file-level include guard and license/header preamble are outside this chunk.
- The matching register offset definitions are in related `nbio_7_4_offset.h`-style headers; this file supplies masks and shifts only.
- AMDGPU register access helpers are responsible for applying these macros correctly, usually with shift/mask extraction or read-modify-write patterns.
- The earlier part of `VF5_0_LINK_CAP` is outside the chunk, so the complete field list for that register requires the previous chunk.
- The later part of `VF8_0_PCIE_CORR_ERR_STATUS` and subsequent `VF8` AER/ATS/ARI registers are outside the chunk.
- Direct consumers found in the AMD GPU tree include `amdgpu/nbio_v7_4.c`, SMU power-management files, and Vega20 powerplay code that include `nbio/nbio_7_4_sh_mask.h`, though this slice itself does not show which of these specific `VF5`-`VF8` macros they use.

## Risks And Edge Cases

- The chunk starts mid-register. Lines 12185-12192 provide only the `VF5_0_LINK_CAP` masks for the later fields; the corresponding register comment, early fields, and all visible `LINK_CAP` shift macros are before this range.
- The chunk ends mid-register. Line 14606 defines `VF8_0_PCIE_CORR_ERR_STATUS__ADVISORY_NONFATAL_ERR_STATUS_MASK`, but the visible nearby source shows the remaining `CORR_INT_ERR_STATUS_MASK` and `HDR_LOG_OVFL_STATUS_MASK` continue after the chunk.
- The file appears to repeat at least some of these exact macro definitions later. For example, `VF5_0_LINK_CNTL__RETRAIN_LINK_MASK`, `VF6_0_COMMAND__IO_ACCESS_EN__SHIFT`, and `VF8_0_PCIE_CORR_ERR_STATUS__ADVISORY_NONFATAL_ERR_STATUS_MASK` each occur once in this chunk and again much later in the same header with the same values. Identical duplicate `#define`s are generally accepted by the preprocessor, but any generated-database drift that changed one copy would become a redefinition warning or, worse, an inconsistent hardware description.
- Most fields are PCIe-standard-looking, but this header does not encode access permissions, write-one-to-clear behavior, reset values, side effects, or sequencing requirements. A field named `*_STATUS_MASK` may represent clear-on-write hardware in actual PCIe config space, but that cannot be confirmed from this chunk alone.
- AER fields are high-risk for manual use because status, mask, and severity registers share many similarly named fields. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros would compile cleanly but target different semantics.
- MSI and MSI-X fields include enable/function-mask/table-offset controls. Wrong masks or shifts in read-modify-write code could affect interrupt delivery for a VF.
- Reserved placeholder definitions such as `DEVICE_STATUS2__RESERVED_MASK`, `SLOT_CAP2__RESERVED_MASK`, `SLOT_CNTL2__RESERVED_MASK`, and `SLOT_STATUS2__RESERVED_MASK` expose whole-register masks. Consumers should avoid treating these as writable feature fields unless a hardware spec explicitly permits it.
- The repeated VF templates are nearly identical. This reduces conceptual complexity but increases the chance that copy/generated differences across VF indices are missed during review.

## Unresolved Cross-Chunk References

- Complete `VF5_0_LINK_CAP` field documentation requires the preceding chunk because this range starts at the late masks for that register.
- Complete `VF8_0_PCIE_CORR_ERR_STATUS`, plus `VF8_0_PCIE_CORR_ERR_MASK`, AER capability/control, header logs, TLP prefix logs, ATS, and ARI fields, require the following chunk.
- The address and base-index information for these registers is not present in this mask header chunk; it must be correlated with generated NBIO offset headers and any register tables that name these fields.
- Any merged report should verify whether the later duplicate `VF5`-`VF8` definitions are a deliberate generated duplication for a second instance/address block or an artifact of the source generation process.
- Hardware-level meaning for field encodings, reset values, legal write values, and side effects must be resolved from PCIe specifications, AMD register databases, or driver code that uses these macros; this chunk only provides bit positions and masks.
