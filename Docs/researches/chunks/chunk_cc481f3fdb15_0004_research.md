# Chunk Research: chunk_cc481f3fdb15_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 7363-9824

## Scope

This chunk is a generated AMD NBIO 7.2.0 shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The public surface is `#define` macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These macros describe bit positions and bit masks for NBIO/BIF PCI configuration registers under `BIF_CFG_DEV0_EPF1`, `BIF_CFG_DEV0_EPF2`, and the beginning of `BIF_CFG_DEV0_EPF3`. In this range there are 2,108 `#define` lines and 350 comment/register-group lines. The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS` and ends in the middle of `BIF_CFG_DEV0_EPF3_LINK_CNTL`.

## APIs And Data Defined

The API is a compile-time bitfield namespace for AMDGPU NBIO 7.2.0 register access. Consumers combine these constants with register addresses from sibling offset/SMN headers and with AMDGPU field helpers to extract, compose, or update PCIe/NBIO configuration fields.

Major visible groups:

- Lines 7363-7580 cover the tail of EPF1 PCIe lane-margining state. The chunk begins with the remaining `LANE_3_MARGINING_LANE_STATUS` status fields, then defines lane 4 through lane 15 `*_MARGINING_LANE_CNTL` and `*_MARGINING_LANE_STATUS` fields. Each lane uses the same four-field layout: receiver number at bits 0-2, margin type at bits 3-5, usage model at bit 6, and payload at bits 8-15.
- Lines 7581-7663 define EPF1 VF resizable BAR capability/control fields. The enhanced capability-list header exposes `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; each VF BAR1 through VF BAR6 capability exposes `VF_BAR_SIZE_SUPPORTED`, and each control register exposes `VF_BAR_INDEX`, `VF_BAR_TOTAL_NUM`, `VF_BAR_SIZE`, and `VF_BAR_SIZE_SUPPORTED_UPPER`.
- Lines 7664-8215 define EPF1 GPUIOV vendor-specific capability fields. These include VSEC list/header fields, SR-IOV shadow state, interrupt enable/status bits for GFX command completion and hang self-recovery, reset control, HVVM mailbox DWORDs, GPUIOV context, total framebuffer, offsets/region controls, peer-to-peer over XGMI enable, per-VF framebuffer size/offset pairs for VF0 through VF30, and scheduler data windows for UVD, VCE, GFX, and UVD1.
- Lines 8216-9369 define the full visible `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block. It starts with conventional PCI config-space fields such as vendor/device IDs, command/status, revision/class codes, BARs, adapter IDs, ROM, capability pointer, interrupt/min-grant/max-latency fields, vendor capability, PM capability, SBRN/FLADJ/DBESL, and PCIe capability registers.
- The EPF2 PCIe capability portion defines device/link capability, control, and status fields, including error-reporting enables, relaxed ordering, payload/read-request sizing, FLR initiation, current/negotiated link speed/width, ASPM and power-management fields, atomic/ARI/LTR/OBFF/TPH capabilities, and Gen2+ link-control/status fields.
- The EPF2 interrupt portion defines MSI and MSI-X fields: capability list pointers, MSI enable/multiple-message/64-bit/per-vector/extended-data bits, message address/data fields, masks/pending bits, MSI-X table size/function-mask/enable bits, and table/PBA BIR plus offset fields.
- The EPF2 advanced error reporting portion defines uncorrectable status/mask/severity fields, correctable status/mask fields, advanced error capability/control fields, header logs, and TLP prefix logs.
- The EPF2 enhanced capability portion defines resizable BAR, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester structures, ending with TPH steering table entries 0 through 63. Repeated table entries use lower and upper 8-bit steering-tag entry fields.
- Lines 9370-9824 begin the `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` address block. The visible EPF3 portion covers conventional PCI config fields through PCIe device/link capability and part of `LINK_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The file is ordered as generated register metadata:

1. Finish an EPF1 lane-margining status register started before this chunk.
2. Emit EPF1 VF resizable BAR and GPUIOV vendor-specific capability fields.
3. Emit one complete EPF2 PCI config/enhanced capability block.
4. Start the next endpoint function block, EPF3, with the same PCI config-space pattern until the chunk boundary cuts through `BIF_CFG_DEV0_EPF3_LINK_CNTL`.

Runtime control flow lives in AMDGPU NBIO and PCIe consumers that include this header. Those consumers decide when to read status registers, write control fields, mask or clear error bits, configure MSI/MSI-X, size BARs, or expose virtualization state.

## State And Data Effects

This header slice has no direct state effects. It does not read or write hardware registers, allocate memory, mutate driver state, take locks, or perform I/O.

The constants indirectly describe hardware state layouts. If used by register programming code, the fields can affect or decode:

- PCIe lane-margining command/status payloads for EPF1 lanes.
- VF BAR sizing and advertised VF BAR capabilities.
- GPUIOV virtualization state, mailbox payloads, per-VF framebuffer allocation, reset/interrupt signaling, and scheduler descriptor windows.
- EPF2/EPF3 PCI config identity, command/status, BARs, power management, PCIe capability, link training state, payload/read-request limits, FLR, MSI/MSI-X programming, AER status/mask/severity, ACS/PASID/ARI/TPH behavior, and power-budget/DPA data.

Most masks are 16-bit or 32-bit hexadecimal literals with an `L` suffix. The `__SHIFT` constants are bit indices used with the matching masks. Many PCI capability registers share a 32-bit register word between two logical 16-bit PCI config registers, so consumers must use both the register address/offset metadata and the appropriate mask width.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_sh_mask.h`; this is the visible NBIO 7.2.0 C consumer in the AMDGPU tree.
- Sibling register-address metadata is required to use these fields. The matching NBIO 7.2.0 offset/SMN headers provide register tokens and base indices, while this file provides only bit layout.
- AMDGPU register helpers and field macros from common AMDGPU headers are the likely consumers for these `__SHIFT`/`_MASK` constants. This chunk itself does not call helpers such as register reads/writes or field encode/decode macros.
- The EPF2/EPF3 names mirror PCI/PCIe architectural capability layouts, so semantic interpretation also depends on PCIe configuration-space rules: capability-list chaining, MSI/MSI-X layout, AER write-clear status semantics, BAR sizing rules, ACS/PASID/ARI/TPH enhanced capability behavior, and power-management state rules.
- GPUIOV fields depend on AMD-specific virtualization protocols outside this header. Names such as `HVVM_MBOX_DW*`, `VF*_FB`, scheduler `*_SCH_DW*`, and `P2P_OVER_XGMI_ENABLE` expose field layouts but not ownership, sequencing, or privilege rules.

## Risks And Invariants

- Naming synchronization is the main invariant. Every mask/shift macro must align with the same register token in sibling address headers and with any default-value or generated metadata for NBIO 7.2.0.
- The chunk is generated and highly repetitive. Manual edits can compile cleanly while silently changing hardware interpretation, especially in lane-indexed fields, VF framebuffer index fields, TPH steering entries, and repeated EPF2/EPF3 config-space blocks.
- Lane margining layouts should remain structurally identical across lanes. This chunk starts after the first half of lane 3, so comparing lane 3 completeness requires the previous chunk.
- GPUIOV per-VF framebuffer registers must keep VF index, size, and offset naming aligned. A copy/paste drift such as a `VF<n>` field inside a `VF<m>` register would be difficult to catch at compile time.
- MSI and MSI-X fields include overlapping 32-bit/64-bit forms such as message-data, mask, and pending registers. Consumers must choose the correct field set based on MSI 64-bit capability and config-space layout.
- AER status, mask, and severity registers intentionally use similar field names with different suffixes. Mixing `STATUS`, `MASK`, and `SEVERITY` macros would produce valid bit operations with incorrect side effects.
- Some register fields represent side-effecting or write-one-to-clear hardware status outside the knowledge encoded here. The header defines bit positions only; it does not encode read-only, write-clear, sticky, privilege, or reset behavior.
- PCIe enhanced capability headers use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields. Incorrect `NEXT_PTR` interpretation can break capability-list traversal even if individual field masks are correct.
- EPF2 appears complete in this chunk, while EPF1 and EPF3 are partial. Merged analysis should avoid treating this chunk as the complete per-file view.

## Unresolved Cross-Chunk References

- Lines before 7363 contain the start of `BIF_CFG_DEV0_EPF1_LANE_3_MARGINING_LANE_STATUS`, the preceding lane 3 control register, lanes 0-2, and earlier EPF1 PCIe capability content.
- Lines before this chunk also contain the address-block context for EPF1; this chunk only shows the tail of that block before moving into VF resizable BAR and GPUIOV fields.
- Lines after 9824 contain the remaining `BIF_CFG_DEV0_EPF3_LINK_CNTL` masks, `BIF_CFG_DEV0_EPF3_LINK_STATUS`, later EPF3 PCIe enhanced capability fields, and likely later endpoint-function blocks.
- Exact register addresses and base indices for the field macros are outside this shift/mask chunk and must be resolved through matching NBIO 7.2.0 offset/SMN headers.
- Runtime users that decide whether these fields are read, written, cleared, virtualized, or merely dumped are outside this chunk. The visible include in `nbio_v7_2.c` identifies a consumer file but not every call site or register access path.
- Hardware protocol details for GPUIOV mailbox/scheduler data, VF framebuffer allocation units, and P2P-over-XGMI enablement are not encoded in these masks and must be researched in adjacent chunks or AMDGPU virtualization code.
