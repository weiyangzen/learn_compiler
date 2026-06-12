# Chunk Research: chunk_ba81ad2cad73_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 91208-93650

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_1_*`, then starts the next address block, `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, at line 93634.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, conditionals, loops, or executable statements. It starts in the middle of `BIF_CFG_DEV0_EPF0_1_STATUS`, after the earlier status shift definitions and first status masks, and it ends in the middle of `BIF_CFG_DEV0_EPF1_1_COMMAND`, after the `SERR_EN` shift and before the remaining command shifts and masks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give bit positions within a register field, usually as small hexadecimal integers such as `0x0`, `0x10`, or `0x1f`.
- `_MASK` constants give the already-positioned bit mask for the same field, usually with an `L` suffix such as `0x000000FFL`, `0xFFFF0000L`, or `0xFFFFFFFFL`.
- Most visible definitions are for `BIF_CFG_DEV0_EPF0_1_*`, representing endpoint/function 0 PCI config and PCIe extended capability fields. The final visible block switches to `BIF_CFG_DEV0_EPF1_1_*`, representing endpoint/function 1.
- Simple whole-register fields appear as shift `0x0` plus mask `0xFFFFFFFFL`, for example BARs, header logs, TLP prefix logs, scheduler dwords, and several opaque GPUIOV dword registers.
- Some generated field names naturally produce doubled suffixes such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; here the first `MASK` is part of the hardware register or field name, while the final `_MASK` is the generated macro kind.

Major visible register families include:

- Standard PCI config header and capability registers: revision/class/prog-interface, cache line, latency, header/BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, PMI capability/status, PCIe capability, device/link capability/control/status, MSI, and MSI-X.
- PCIe virtual-channel and device serial number capabilities: VC enhanced capability headers, port VC capability/control/status, VC0/VC1 resource capability/control/status, and serial-number dwords.
- Advanced Error Reporting: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR-related extended capabilities: physical BAR enhanced capability registers, power budget, Dynamic Power Allocation, secondary PCIe capability, lane equalization for lanes 0-15, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, Data Link Feature, 16 GT/s PHY, margining, and VF resizable BAR capability/control fields.
- GPU I/O virtualization vendor-specific capability: GPUIOV enhanced capability/header, SR-IOV shadow, interrupt enable/status for GFX/UVD/UVD1/VCE and HVVM mailbox events, reset control, HVVM mailbox dwords, context/FB accounting, scheduler offsets, region and P2P-over-XGMI enable fields, VF0-VF30 framebuffer size/offset pairs, and UVD/VCE/GFX/UVD1 scheduler dwords.
- The next address block begins with EPF1 vendor ID, device ID, and the first part of command-register shifts.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion by C code that includes this generated header.

Typical consuming code includes `nbio_2_3_offset.h` for register addresses and this file for field masks/shifts. Register-access helpers then combine an offset macro with a mask and shift macro to read, update, or test a specific hardware field. This chunk therefore affects runtime behavior indirectly: wrong constants can make otherwise valid MMIO access code read or write the wrong bits in PCIe, SR-IOV, interrupt, error-reporting, or GPUIOV configuration registers.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe bit layout for hardware state owned by NBIO/PCIe configuration space.
- Consumer-visible state includes PCI command/status bits, power-management capability state, PCIe device/link settings, MSI/MSI-X setup, AER status and masks, virtual-channel allocation, ATS/PASID/PRI state, SR-IOV VF counts and BARs, DLF/16GT/margining state, and GPUIOV mailbox, interrupt, framebuffer-allocation, and scheduler fields.
- The shift/mask pairs are part of a generated ABI between the register database and driver code. Consumers may use token-pasting or macro naming conventions rather than direct handwritten references.
- Some registers are status-like and may be write-one-to-clear or hardware-updated in runtime code, but this chunk only exposes bit positions; access semantics must be verified in consumers or hardware documentation.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk gives fields, not register addresses.
- The paired default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; reset/default values are outside this chunk.
- Direct users of `nbio_2_3_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Display resource code such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes the NBIO 2.3 offset header; field-level use from this specific chunk depends on whether those paths also include or indirectly reach the mask header.
- Runtime register access depends on AMDGPU MMIO/config helpers and common bitfield helpers that apply `FIELD_MASK`, shift, and mask constants.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently enable, disable, clear, or misinterpret the wrong PCIe or virtualization field.
- Shift and mask macros must stay paired by exact generated name. Renaming a field can break token-pasting consumers even when the numeric value is unchanged.
- The chunk begins and ends mid-register. Local validators must not treat the missing `BIF_CFG_DEV0_EPF0_1_STATUS` context or missing `BIF_CFG_DEV0_EPF1_1_COMMAND` masks as corruption.
- Duplicated shapes are intentional. Many capability-list headers share `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; VF framebuffer registers repeat the same size/offset layout for VF0 through VF30; scheduler dword registers are full-width opaque dwords.
- Generated names with `MASK_MASK` are expected for hardware fields whose names already include `MASK`. Simplifying them would break consumers.
- Full-width masks such as `0xFFFFFFFFL` rely on compiler treatment of the `L` suffix and surrounding register helper types. Consumers should avoid narrowing these values in signed contexts.
- GPUIOV mailbox and interrupt bitmaps encode per-engine and per-VF state. Off-by-one edits in repeated VF fields or shifts can compile cleanly while routing acknowledgements/status to the wrong VF.

## Unresolved Cross-Chunk References

- Lines before 91208 contain the start of `BIF_CFG_DEV0_EPF0_1_STATUS`, including the register comment and earlier status shift/mask definitions.
- Lines after 93650 contain the rest of `BIF_CFG_DEV0_EPF1_1_COMMAND`, including `FAST_B2B_EN`, `INT_DIS`, and the command-register masks.
- The offset values for every visible register are in `nbio_2_3_offset.h`, outside this chunk.
- Reset/default values for these fields are in `nbio_2_3_default.h`, outside this chunk.
- Runtime behavior and access semantics are implemented in NBIO, MXGPU, SMU, PCIe, and virtualization consumers outside this generated header.
- The upstream register generator or hardware database that explains field ordering, reserved holes, and capability layout is not visible in this chunk.
