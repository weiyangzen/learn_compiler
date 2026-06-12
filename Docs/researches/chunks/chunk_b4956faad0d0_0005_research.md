# Chunk Research: chunk_b4956faad0d0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 9750-12184

## Scope

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header segment. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime statements. The exported surface is a set of `#define` symbols that encode bit shifts and masks for PCI/PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_*`.

The chunk starts mid-register at the tail of virtual function 1 (`VF1`) PCIe uncorrectable error mask definitions, then finishes the visible VF1 PCIe advanced error/ATS/ARI fields. It then covers complete PCIe configuration field blocks for virtual functions `VF2`, `VF3`, and `VF4`, and ends inside the early `VF5` block at `BIF_CFG_DEV0_EPF0_VF5_0_LINK_CAP__PM_SUPPORT_MASK`.

Observed define volume in this line range: 2139 preprocessor definitions, split into 1068 `__SHIFT` constants and 1071 `_MASK` constants.

## API Surface

The usable API is the macro namespace itself. Each field normally appears as a pair:

- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>_MASK`

The visible exported groups are:

- VF1 tail, lines 9750-9920: continuation of `PCIE_UNCORR_ERR_MASK`, then `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, four `PCIE_HDR_LOG*` registers, four `PCIE_TLP_PREFIX_LOG*` registers, `PCIE_ATS_*`, and `PCIE_ARI_*`.
- VF2 block, lines 9923-10605: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`, followed by a full VF2 config-space macro set from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF3 block, lines 10607-11288: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, with the same generated register families as VF2.
- VF4 block, lines 11291-11972: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`, again mirroring VF2/VF3 through `PCIE_ARI_CNTL`.
- VF5 start, lines 11975-12184: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf5_bifcfgdecp`, then early config-space fields from `VENDOR_ID` through the beginning of `LINK_CAP`.

Core PCI configuration register fields include:

- Identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, and `ADAPTER_ID`.
- Command/status controls: `COMMAND` fields for I/O, memory, bus mastering, parity/SERR, fast back-to-back, and interrupt disable; `STATUS` fields for capability list, interrupt status, target/master aborts, SERR, and parity.
- Header/BAR plumbing: `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, and `CAP_PTR`.
- Interrupt capability registers: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MSI_*`, and `MSIX_*`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot capability/status/control 2 placeholders.
- Advanced PCIe/VSEC/AER registers: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status/mask/severity, advanced error capability control, header log, and TLP prefix log fields.
- Translation/routing enhancements: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers include this header and use these constants in preprocessor expressions or inline register helpers. The effective flow is data-driven:

1. Driver code chooses a generated register symbol from a companion address header.
2. Driver code applies this chunk's `__SHIFT` and `_MASK` macros to extract or compose a field value.
3. The resulting value is read from or written to the hardware register through AMDGPU register access helpers.

Because the file is a pure register contract, ordering in the chunk matters mainly for generation/readability and for adjacent chunk merging. It does not create runtime sequencing.

## State Model

The represented state is PCI/PCIe configuration state for NBIO virtual functions, not C program state.

- `COMMAND` and `DEVICE_CNTL` masks represent writable control bits such as memory access enable, bus mastering, error reporting enables, relaxed ordering, max payload size, max read request size, no-snoop, and function-level reset initiation.
- `STATUS`, `DEVICE_STATUS`, `LINK_STATUS`, and AER status fields represent hardware-observed state and error latches such as parity, target/master abort, correctable/non-fatal/fatal errors, pending transactions, link speed/width, link training, bandwidth management, and autonomous bandwidth changes.
- `DEVICE_CAP`, `LINK_CAP`, and `DEVICE_CAP2` describe capability state exposed by hardware, including payload support, FLR support, completion timeout support, atomic operation routing/completion support, LTR/OBFF support, TPH completer support, emergency power reduction support, and 10-bit tag support.
- MSI/MSI-X fields model interrupt programming state: message address/data, per-vector masks, pending bits, table/PBA BIR and offsets, MSI-X enable, and MSI-X function mask.
- AER fields model error reporting state: uncorrectable error status/masks/severity, correctable status/masks, ECRC generation/check controls, first-error pointer, multi-header logging, and TLP prefix logging.
- ATS and ARI fields model extended PCIe feature state: invalidate queue depth, page-aligned/global invalidation support, ATC enable, ARI next function number, and ARI function grouping controls.

Most fields are replicated exactly across VF2, VF3, and VF4, with the virtual-function number embedded in the macro name. VF5 begins the same pattern but is incomplete in this chunk.

## Dependencies

Visible dependencies are naming and layout contracts rather than C includes.

- This header depends on the generated AMD register naming convention used across `asic_reg/nbio`: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Consumers likely pair these masks with address/offset definitions from the corresponding NBIO 7.4 address header, usually adjacent to this `*_sh_mask.h` file. This chunk does not define register offsets.
- Runtime consumers are expected to use AMDGPU register access and field helper macros that accept separate shift and mask constants. Incorrect pairing with another ASIC generation or another VF namespace would silently target wrong bits.
- The PCIe field names match PCI/PCIe capability concepts: standard config header, PCIe capability, MSI/MSI-X, VSEC, AER, ATS, and ARI.
- Address block comments for VF2, VF3, VF4, and VF5 are visible, but the actual base address mapping is external to this chunk.

## Register Family Notes

### VF1 Tail

The first lines continue from the previous chunk inside `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`. The fields cover uncorrectable AER conditions such as DLP, surprise down, poisoned TLP, flow control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, and TLP prefix blocked. The chunk then supplies severity bits and correctable AER masks/status, advanced error capability control, header/TLP prefix logs, ATS, and ARI fields for VF1.

### VF2, VF3, and VF4

VF2, VF3, and VF4 are complete generated blocks in this range. Each block has the same broad shape:

- Standard PCI config identity, command/status, class, header, BAR, ROM, cap pointer, and interrupt-line fields.
- PCIe capability and device/link capability/control/status fields, including second-generation capability/control/status registers.
- MSI and MSI-X capability programming fields.
- PCIe vendor-specific enhanced capability and AER enhanced capability fields.
- AER status, mask, severity, log, ATS, and ARI fields.

The repeated structure implies these macros are intended to expose the same virtual PCIe endpoint function layout for multiple SR-IOV VFs. The macro prefixes remain the only visible differentiator.

### VF5 Start

VF5 starts at line 11975 and only reaches `LINK_CAP` in this chunk. It includes standard identity/config/header/BAR/capability pointer fields, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, and the first three `LINK_CAP` mask constants. The rest of `VF5_0_LINK_CAP` and subsequent VF5 register families are unresolved into the next chunk.

## Risks

- The chunk boundary splits logical register groups. The starting VF1 `PCIE_UNCORR_ERR_MASK` group began before line 9750, and the ending VF5 `LINK_CAP` group continues after line 12184. A merged report must not treat either as complete from this chunk alone.
- The macros are highly repetitive and differ mostly by VF number. Copy/paste or generator drift could produce a valid-looking macro name with a wrong mask. Review should compare within a VF block and across VF2/VF3/VF4 patterns.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must use appropriate integer widths and avoid accidental sign-extension assumptions on non-Linux or unusual compile environments.
- Shift and mask pairs are separate macros. Call sites that mix a `VF2` shift with a `VF3` mask, or a `STATUS` mask with a `MASK` register field, would compile but encode the wrong hardware semantics.
- AER fields contain names such as `*_MASK_MASK`, because the register field itself is named `*_MASK`. This is intentional generated naming, but it is easy to misread in scripts or manual reviews.
- These definitions do not express access permissions, side effects, write-one-to-clear behavior, reset values, or hardware timing. Consumers need register documentation or generated address metadata for safe writes, especially for error status, FLR, MSI/MSI-X, ATS, and ARI controls.
- Values are ASIC-specific. Similar NBIO headers for other generations should not be used as substitutes without verifying every field position.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_c97412877715_0004` must contain the beginning of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, including its comment label and earlier shift constants before line 9750.
- Earlier chunks likely contain the start of the VF1 address block and complete VF0/VF1 standard PCIe config sections. This chunk only sees VF1 AER/ATS/ARI tail fields.
- Next chunk `chunk_06e2f2eb170f_0006` must continue `BIF_CFG_DEV0_EPF0_VF5_0_LINK_CAP` after `PM_SUPPORT_MASK`, then likely complete the remaining VF5 PCIe capability, MSI/MSI-X, VSEC, AER, ATS, and ARI fields.
- Register offsets, base addresses, include guards, and file-level context are outside this chunk. The final per-file merge needs adjacent chunks and companion generated headers to explain complete integration.
