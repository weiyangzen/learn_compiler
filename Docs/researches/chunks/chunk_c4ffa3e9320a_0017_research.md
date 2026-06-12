# Chunk Research: chunk_c4ffa3e9320a_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 39076-41527

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header segment. It contains C preprocessor constants for PCI configuration-space bitfields, not executable C logic. The visible range has 2,097 `#define` lines: 1,063 `__SHIFT` macros and 1,066 `_MASK` macros, plus a small number of macros whose names contain `_MASK` as part of the field spelling.

The chunk begins inside `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`, continues through the end of the `BIF_CFG_DEV0_EPF0_2` GPU I/O virtualization block, then starts a new generated address block named `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`. The `BIF_CFG_DEV0_EPF1_1` section covers standard PCI config header fields, PCIe capabilities, error reporting, BAR sizing, power management, SR-IOV, and the beginning of the vendor-specific GPUIOV mailbox fields. The chunk ends inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`.

## APIs And Data Defined

The API surface is a generated macro namespace consumed by AMDGPU code:

- `BIF_CFG_DEV0_EPF0_2_*__FIELD__SHIFT` and `BIF_CFG_DEV0_EPF0_2_*__FIELD_MASK` constants for endpoint/function `EPF0_2`.
- `BIF_CFG_DEV0_EPF1_1_*__FIELD__SHIFT` and `BIF_CFG_DEV0_EPF1_1_*__FIELD_MASK` constants for endpoint/function `EPF1_1`.
- Comment markers of the form `//REGISTER_NAME` group each register's fields; one marker, `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, starts the `EPF1_1` block.

Major visible register families include:

- PCIe BAR capability/control fields: BAR size support, BAR index, BAR total count, and BAR size for BAR4 continuation plus BAR5/BAR6 in `EPF0_2`, and BAR1 through BAR6 in `EPF1_1`.
- PCIe power and dynamic power allocation fields: power budget enhanced capability list/data/capability, DPA capability, DPA latency/status/control, and per-substate power allocation registers.
- PCIe link training/equalization fields: secondary enhanced capability list, `LINK_CNTL3`, lane error status, and lane 0-15 equalization control fields.
- Access control and address translation capabilities: ACS, ATS, page request interface, PASID, TPH requester, multicast, LTR, and ARI fields.
- SR-IOV fields: enhanced capability list, capability/control/status, VF counts and stride, VF device ID, supported/system page size, VF BAR base addresses, and migration state array offset.
- Vendor-specific GPUIOV fields: VSEC list/header, SR-IOV shadow, interrupt enable/status, reset control, hypervisor/virtual-function mailbox DWords, context, total framebuffer, per-VF framebuffer allocation fields, and UVD/VCE/GFX scheduler DWords.
- Standard `EPF1_1` PCI config header fields: vendor/device ID, command/status, class/revision, cache/latency/header/BIST, base address registers, adapter ID, ROM base, capability pointer, interrupt line/pin, and grant/latency fields.
- PCI/PCIe capability fields: power management capability/status-control, PCIe capability/device/link capability-control-status generations, MSI/MSI-X, virtual channel resources, device serial number, and advanced error reporting status/mask/severity/control/logging.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by register access code that reads, writes, or updates PCIe/NBIO configuration fields.

The typical consuming flow is:

1. An AMDGPU source file includes `nbio_7_0_sh_mask.h` together with matching offset/address headers.
2. Register helper macros token-paste or directly reference a register field's `__SHIFT` and `_MASK` constants.
3. The helper reads a register value, masks and shifts the selected field, then returns or updates the field value.
4. Higher-level NBIO, SOC15, or power-management logic uses those field operations to configure PCIe capabilities, virtualization, interrupts, and error handling.

Because the chunk contains only constants, it changes control flow only indirectly. Incorrect shifts or masks can cause consuming code to test the wrong status bit, enable the wrong control bit, or write a malformed multi-bit field.

## State And Data Effects

- The chunk itself has no mutable state, storage, functions, or side effects.
- Its constants describe layout within hardware configuration registers. State mutations occur in consumers that combine these masks/shifts with MMIO or config-space accesses.
- The visible fields can affect PCI command/status state, PCIe link status and equalization, MSI/MSI-X state, virtual channel resource state, power management and DPA state, ACS/ATS/PASID/page request controls, SR-IOV VF layout, AER error masks/severity/logs, GPUIOV interrupt state, reset control, VF mailbox handshakes, and per-VF framebuffer/scheduler metadata.
- `_MASK` values include 8-bit, 16-bit, 32-bit, and sparse bitfield masks. Several registers have all-ones `0xFFFFFFFFL` masks for whole-DWord fields such as BAR base addresses, scheduler DWords, and error log words.
- Naming is stateful from the consumer's perspective: `EPF0_2` and `EPF1_1` identify different generated configuration blocks even when field shapes are repeated.

## Dependencies

- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching register offset header for this ASIC family is expected to provide register addresses; this `*_sh_mask.h` file provides only bit positions and masks.
- AMDGPU register helpers depend on the conventional generated naming scheme: `REGISTER__FIELD__SHIFT` paired with `REGISTER__FIELD_MASK`.
- PCIe capability semantics come from the hardware register database and PCIe/SR-IOV/AER/ACS/ATS/PASID capability layouts; this chunk does not define symbolic enum values for field contents.
- Neighbor chunks in the same file define earlier `EPF0_2` fields before BAR4 and later `EPF1_1` fields after the mailbox DWord visible here.

## Risks And Invariants

- The main invariant is exact generated bitfield fidelity. A one-bit shift or mask error can silently corrupt hardware configuration, because most consumers compile successfully as long as the macro name exists.
- `__SHIFT` and `_MASK` macros must remain paired by register and field name. Local chunk validation is incomplete because the range starts and ends in the middle of register definitions.
- Repeated register shapes are intentional. For example lane equalization registers repeat across lanes 0-15, DPA substate power registers repeat across substates 0-7, SR-IOV VF BARs repeat across BAR indices, and GPUIOV VF framebuffer fields repeat across VF0-VF15.
- Widths are part of the ABI. Fields such as `SRIOV_TOTAL_VFS`, `VF_DEVICE_ID`, and `VENDOR_ID` are 16-bit; mailbox and scheduler DWord fields can cover an entire 32-bit register.
- Some fields represent write-sensitive controls or status bits, including reset, interrupt enable/status, error mask/severity, page request response failure, and SR-IOV enable bits. Consumers must apply the generated masks without broad writes that disturb adjacent fields.
- The `L` suffix on mask constants is consistent with generated kernel headers and should not be normalized away without checking all macro consumers and compiler-width assumptions.
- The file is generated-style data. Manual reformatting, renaming, sorting, or deduplicating repeated blocks risks breaking token-pasting consumers even if the visible numeric values look equivalent.

## Unresolved Cross-Chunk References

- Lines before 39076 contain the start of `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`, including the `BAR_INDEX` and `BAR_TOTAL_NUM` shift macros. This chunk only sees `BAR_SIZE__SHIFT` and the masks for that register.
- Lines before this range also contain the earlier standard/capability fields for `BIF_CFG_DEV0_EPF0_2`; only its later PCIe extended capabilities and GPUIOV fields are visible here.
- Lines after 41527 contain the missing `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1__VF15_RCV_VALID__SHIFT` and all masks for `HVVM_MBOX_DW1`, followed by the rest of the `EPF1_1` GPUIOV vendor-specific block.
- Absolute register addresses, base indices, and address-block placement are outside this `sh_mask` chunk and must be resolved from matching NBIO offset/address headers.
- Runtime use sites that determine which `EPF0_2` or `EPF1_1` fields are actually programmed are outside the chunk, primarily in NBIO v7.0, SOC15, SR-IOV/GPUIOV, interrupt, power, and PCIe setup code.
