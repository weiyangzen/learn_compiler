# Chunk Research: chunk_b7a96b8fd47f_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 14630-17132

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants only: 2,124 `#define` lines, organized as 1,062 `__SHIFT` macros and 1,062 matching `_MASK` macros. There are no functions, structs, enums, variables, conditionals, includes, or executable statements in this range.

The slice starts at the `BIF_CFG_DEV0_EPF0_VF12_0_PCIE_HDR_LOG3` register-field block, after earlier VF12 Advanced Error Reporting fields. It then covers complete PCI/PCIe configuration-space field definitions for virtual functions VF13, VF14, and VF15, followed by BIF system/PF aperture fields, SYSHUB indirect fields, RCC strap fields, RCC endpoint fields, and the beginning of downstream-port RCC/PCIe fields. It ends after `PCIE_LC_SPEED_CNTL` in `nbio_nbif_rcc_dwnp_dev0_BIFDEC1`; later downstream `PCIE_LC_CNTL2`, strap, LTR, and RCC PF blocks continue after this chunk.

## APIs And Data Defined

The exported surface is a set of globally visible preprocessor symbols for hardware bitfield packing and extraction:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register position.

Major address blocks and register families:

- Tail of `BIF_CFG_DEV0_EPF0_VF12_0`: AER header log/prefix log fields plus ATS and ARI enhanced capability fields.
- Complete `nbio_nbif_bif_cfg_dev0_epf0_vf13_bifcfgdecp`, `vf14`, and `vf15` blocks: standard PCI config fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER status/mask/severity/header-log fields, TLP prefix logs, ATS controls, and ARI controls.
- `nbio_nbif_bif_bx_pf_SYSPFVFDEC[0..767]`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` fields for PF/VF MMIO aperture indexing.
- `nbio_nbif_bif_bx_pf_SYSDEC[0..767]`: SYSHUB/PCIE indirect index/data fields, SBIOS and BIOS scratch registers, BIF RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/control/completion fields.
- `nbio_nbif_syshub_mmreg_ind_syshubdec[32..39]`: direct `SYSHUB_INDEX` and `SYSHUB_DATA` indirect-access fields.
- `nbio_nbif_rcc_strap_BIFDEC1[13440..14975]`: PX-capable strap and Dev0/EPF0 strap fields for function enable, device ID, revision, D1/D2 support, and legacy device type.
- `nbio_nbif_rcc_ep_dev0_BIFDEC1[13440..14975]`: endpoint PCIe scratch/control/interrupt/status/RX/TX/LTR/DPA/PME/error/link-speed fields.
- `nbio_nbif_rcc_dwn_dev0_BIFDEC1[13440..14975]`: downstream PCIe reserved/scratch/control/config/RX/bus/cfg fields.
- `nbio_nbif_rcc_dwnp_dev0_BIFDEC1[13440..14975]`: downstream-port PCIe error, RX, and link-speed field definitions through the chunk end.

Representative field domains include PCI command/status bits, revision/class/header/BIST fields, BAR and ROM base address fields, subsystem IDs, capability linked-list pointers, PCIe device/link capabilities and controls, MSI/MSI-X table/PBA controls, AER uncorrectable/correctable status masks and severity selectors, ATS translation control, ARI function grouping, scratch registers, interrupt enables/status bits, CAM programming fields, LTR policy controls, DPA substates, requester ID composition, and error-reporting controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the already-open VF12 PCIe AER/ATS/ARI capability region.
2. Emit three nearly identical complete virtual-function config blocks for VF13, VF14, and VF15.
3. Emit PF/VF system aperture, system decode, and SYSHUB indirect mask definitions.
4. Emit RCC strap and endpoint/downstream PCIe control mask definitions.
5. Stop inside the downstream-port RCC PCIe block.

Runtime behavior is entirely in consumers. Driver code includes this header, combines these field masks and shifts with companion register offset macros, and then uses AMDGPU/SOC15 register helpers to construct, update, read, or decode MMIO/config-space register values.

## State And Data Effects

This chunk declares no software storage and has no direct side effects. The macros describe hardware state surfaces that can be observed or modified by other code.

For VF13-VF15, the represented state is mostly virtual-function PCI/PCIe configuration state: command/status enables, BAR images, interrupt line/pin values, PCIe link/device negotiation state, MSI/MSI-X programming, AER error latches and masks, ATS enable/STU fields, and ARI grouping/next-function fields. The VF12 portion represents the tail of the same capability pattern.

For BIF/SYS/RCC blocks, the represented state includes indirect register-window selectors/data, BIOS scratch values, BIF interrupt routing for RLC/VCE/UVD command/hang/VM-busy events, GFX MMIO CAM remap entries, strap-derived device/function capabilities, endpoint/downstream error policy, FLR/PMI/config decode controls, LTR/DPA/PME power-management controls, requester-ID fields, and PCIe link-speed enable straps.

Many fields are status, interrupt, error, or control bits. The header records only bit placement; it does not encode access type, reset value, write-one-to-clear behavior, sticky/latch behavior, privilege requirements, or required ordering around hardware programming.

## Dependencies

Visible and inferred dependencies:

- C preprocessor support for the `#define` macros.
- Companion NBIO 6.1 offset/address headers that define the registers corresponding to these shift/mask names. This chunk provides field layout only, not register offsets.
- AMDGPU/NBIO register access helpers that apply masks and shifts consistently.
- PCI/PCIe capability semantics for command/status, MSI/MSI-X, AER, ATS, ARI, LTR, DPA, PME, requester ID, and link control fields.
- The external hardware register database that generated `nbio_6_1_sh_mask.h`; this local slice has no independent validation for field widths, legal values, or access policy.

The file-level include guard and any higher-level generated metadata are outside this line range.

## Risks And Invariants

- Boundary incompleteness: the chunk begins at `BIF_CFG_DEV0_EPF0_VF12_0_PCIE_HDR_LOG3`, so earlier VF12 AER capability, uncorrectable/correctable status, masks, severity, and `PCIE_HDR_LOG0-2` fields are outside this report.
- Boundary incompleteness: the chunk ends after `PCIE_LC_SPEED_CNTL`; `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, `LTR_MSG_INFO_FROM_EP`, and later RCC PF blocks follow in the next chunk.
- Mask/shift pairs are a strict invariant. Consumers commonly assume each field has a matching `__SHIFT` and `_MASK` name with compatible width and position.
- VF13, VF14, and VF15 are highly repetitive. A generation error in only one VF block would compile cleanly but affect only that virtual function's PCIe config behavior.
- Several masks use high bits or full 32-bit masks such as `0x80000000L` and `0xFFFFFFFFL`. Consumer code should use unsigned-width-safe register operations to avoid signed `long` surprises.
- Status/error/interrupt fields are behaviorally sensitive. Misprogramming AER masks/severity, interrupt enables, FLR extension, LTR/DPA, or error-reporting disable bits can hide hardware faults, spuriously report faults, or alter PCIe recovery behavior.
- Generic register names such as `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, and `PCIE_LC_SPEED_CNTL` live in the global preprocessor namespace after inclusion. Mixing incompatible ASIC-family generated headers in one translation unit can create macro conflicts or wrong-field use.
- This header does not document reserved bits or legal enumerations. Writing a masked value that is syntactically well formed can still violate hardware programming requirements.

## Unresolved Cross-Chunk References

- Previous chunk: the start and most of the VF12 PCIe configuration block precede line 14630, including earlier AER status/mask/severity fields and `PCIE_HDR_LOG0-2`.
- Next chunk: the downstream-port RCC block continues after line 17132 with `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, `LTR_MSG_INFO_FROM_EP`, then RCC PF BIFPFVFDEC/BIFDEC fields.
- Whole-file context: the header guard, license/provenance comments, and final `#endif` are outside this chunk.
- Companion files: corresponding register offsets and base indices are not present in this `sh_mask` range and must be resolved from nearby NBIO 6.1 offset headers or generated register tables.
- Consumer behavior: exact call sites, programming sequences, locking, polling, and interrupt handling for these NBIO PCIe fields are outside the chunk and cannot be inferred from masks alone.
