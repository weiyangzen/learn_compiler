# Chunk Research: chunk_08bcb7d1a117_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 1-2526

## Scope

This chunk is the opening slice of the generated AMD NBIO 4.3.0 register field mask header. It begins with the AMD/MIT-style license and the `_nbio_4_3_0_SH_MASK_HEADER` include guard, then defines compile-time C preprocessor constants for NBIO/BIF/RCC/GDC register bit positions and masks.

The range contains 2,103 visible `#define` entries: 1 include-guard define plus 1,051 `__SHIFT` constants and 1,051 `_MASK` constants. There are no functions, structs, enums, inline helpers, executable statements, or runtime declarations. The macro API follows the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index and `REGISTER__FIELD_MASK` gives the packed field mask.

## APIs And Data Defined

The chunk exports field metadata for these address blocks:

- `nbio_nbif0_bif_bx_SYSDEC`: indirect PCIe index/data windows, BIOS/SBIOS/driver/FW scratch registers, graphics MMIO CAM address/remap/control fields, and scratch blocks.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, and `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: downstream/downport/endpoint PCIe controls for error reporting, hidden config decode, link-generation straps, LTR, DPA, requester ID, RX/TX policy, interrupt enable/status, PME, and endpoint capability straps.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF MMIO indirect index/data fields, including `MM_OFFSET`, `MM_APER`, and high offset metadata.
- `nbio_nbif0_bif_bx_BIFDEC1`: core BIF controls including bus coherency/stall behavior, reset/link train bits, interrupt control, clock request pad control, feature control, doorbell control and interrupts, framebuffer read/write enable, transaction pending fields, graphics address LUT entries, ring-buffer control/base/read/write pointers, and MP1 interrupt control.
- `nbio_nbif0_rcc_dev0_BIFDEC1` and `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: RCC device-level SR-IOV, BACO, reset, VDM, margining, GPU IOV, console IOV, peer register and framebuffer windows, bus number capture/listing, XDMA aperture, config aperture, peer BAR offsets, MSI-X vector/PBA table fields, and several endpoint function controls.
- `nbio_nbif0_rcc_strap_BIFDEC1`: strap-derived capability/configuration fields for BIF, port, and endpoint functions. This is the largest visible group and includes PCIe generation enable/disable straps, ROM/VGA/GPU IOV related straps, LTR/ASPM/timer settings, ACS/AER/ARI/ATS/PASID/VC/DPA/MSI/MSI-X/PME capability straps, BAR sizing, subsystem/device IDs, alternate protocol/RTR/DOE controls, and endpoint function 0/1 strap fields.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF-visible BIF status and error logs, doorbell self-ring GPA aperture, HDP coherency flush controls, per-engine GPU HDP flush request/done bits, transaction pending bits, and address LUT bypass.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: PF endpoint RCC error log, doorbell aperture enable, config memory size/reserved fields, and IOV function identifier.
- `nbio_nbif0_gdc_GDCDEC`: GDC fields for SHUB non-PF MMREG request handling, NBIF graphics doorbell status, ATDMA arbitration/misc control, and GDC ATOMIC-related controls.
- `nbio_nbif0_bif_bx_dev0_epf0_vf0_BIFPFVFDEC1`: VF0 BIF equivalents for HDP flush request/done, transaction pending, LUT bypass, mailbox transmit/receive buffers, mailbox handshakes, mailbox interrupt enable, and compact VM/HV mailbox fields.
- `nbio_nbif0_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`: VF0 MMIO indirect index/data/high-index fields.
- `nbio_nbif0_rcc_dev0_epf0_vf0_BIFPFVFDEC1`: the first VF0 RCC error-log and doorbell-aperture-enable fields; this block continues beyond the requested range.

Some comment-only register headings have no field defines in this chunk, for example `BIF_BX0_BIF_RLC_INTR_CNTL`, `BIF_BX0_BIF_VCE_INTR_CNTL`, `BIF_BX0_BIF_UVD_INTR_CNTL`, `BIF_BX0_CC_BIF_BX_PINSTRAP0`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP20` through `STRAP25`, and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP7`. These likely represent reserved, absent, or generated-empty register definitions.

## Control Flow

There is no runtime control flow in this chunk. It contributes to driver control flow only through compile-time constants used by AMDGPU register helpers.

Typical consuming flow:

1. NBIO 4.3.0 implementation code includes `nbio_4_3_0_offset.h` for register addresses and this `nbio_4_3_0_sh_mask.h` file for field masks and shifts.
2. Driver code builds or decodes register values with token-pasting helpers such as `REG_SET_FIELD`/`REG_GET_FIELD`, or with direct mask/shift expressions.
3. The resulting values are read from or written to MMIO/SMN/PCIe-facing hardware registers by the relevant NBIO, BIF, RCC, SMU, SR-IOV, doorbell, interrupt, or HDP-flush paths.

Within this range, the implied hardware flows are register programming flows rather than software algorithms: PCIe capability/strap interpretation, SR-IOV PF/VF configuration, endpoint/downstream error handling, BIF bus and reset controls, doorbell routing, mailbox handshakes, HDP coherency flush request/done synchronization, and GPU IOV/peer aperture setup.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state:

- Scratch registers provide firmware, BIOS, SBIOS, and driver communication/storage fields.
- PCIe/RCC controls affect error reporting, hidden configuration register decode, link generation capability, LTR/DPA/PME behavior, requester IDs, RX/TX policy, atomic/PASID/TPH handling, and interrupt status/enable/clear bits.
- BIF control fields affect MMIO indirect access, VGA/GPU memory coherency, HDP flush behavior, doorbell monitor and interrupt behavior, framebuffer enable, transaction-pending status, reset behavior, and BIF ring-buffer operation.
- Strap fields model latched hardware/platform capabilities, including PCIe generation support, BAR sizing, virtual function mapping, SR-IOV/GPUIOV, ACS/AER/ATS/PASID/DPA/MSI/MSI-X/PME/DOE/RTR capability exposure, and endpoint/port identity values.
- PF/VF mailbox fields encode transmit/receive message buffers plus valid/ack handshakes; misuse can desynchronize host/guest or PF/VF communication.
- HDP flush request/done fields expose per-engine bits for CP0-CP9, SDMA0-SDMA1, and reserved engine slots, providing synchronization state for cache/coherency operations.

Because all data is compile-time macro data, failures manifest in consumers as incorrect hardware programming or incorrect status decoding rather than local memory corruption.

## Dependencies

- Direct in-tree includes found for this header are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- These consumers include the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies register address macros. This chunk supplies only bitfield positions and masks.
- Common AMDGPU register helper macros and generated-access patterns depend on exact macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The register names overlap conceptually with other generated NBIF/NBIO generations, but this file is ASIC-specific contract data. Similar macro names in other headers, such as `nbif_6_3_1_sh_mask.h`, must not be assumed interchangeable because masks can differ.
- The header guard opened in this chunk is closed much later in the 82,050-line source file, outside the requested range.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect shift or mask can silently target the wrong hardware bit, especially for control fields that enable/disable error reporting, SR-IOV access, doorbells, resets, or HDP flushes.
- Macro spelling is part of the API. Token-pasting consumers will fail to compile if a register or field macro is renamed even when the numeric value is unchanged.
- Repeated indexed register families must remain aligned. Examples include BIOS/SBIOS/driver/FW scratch registers, GFX MMIO CAM entries, NBIF GFX address LUT entries, DPA substate power allocation entries, peer framebuffer offsets, MSI-X vectors, power-budget strap entries, HDP flush engine bits, and mailbox DW0-DW3 buffers.
- Some masks are full-width `0xFFFFFFFFL`, while others are one-bit or narrow multi-bit fields. Consumers must preserve reserved bits appropriately when doing read-modify-write sequences.
- Several fields are status/clear or request/done pairs. Examples include PCIe error-received clear bits, doorbell interrupt clear/status bits, BIF atomic error clear bits, HDP flush request/done, and mailbox valid/ack bits. Treating them as ordinary persistent configuration bits can lose events or wedge handshakes.
- Strap fields represent latched hardware or firmware policy. Runtime code should normally treat them as capability inputs, not arbitrary software configuration knobs.
- Comment-only register headings may tempt consumers to assume missing masks exist. Absence of field macros in this chunk means code cannot use standard generated field helpers for those headings without definitions elsewhere.
- This is generated-style hardware data. Manual edits risk diverging from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The chunk starts at the file prologue and opens the include guard, but the closing `#endif` is outside this range.
- The source file continues for tens of thousands of lines after line 2526 with additional NBIO 4.3.0 field definitions. This chunk is not a complete per-file model.
- Line 2526 ends immediately after `RCC_DEV0_EPF0_VF0_RCC_DOORBELL_APER_EN__BIF_DOORBELL_APER_EN_MASK`. The same VF0 RCC block continues at line 2527 with `RCC_DEV0_EPF0_VF0_RCC_CONFIG_MEMSIZE`, `RCC_DEV0_EPF0_VF0_RCC_CONFIG_RESERVED`, `RCC_DEV0_EPF0_VF0_RCC_IOV_FUNC_IDENTIFIER`, and then a VF0 BIFDEC2 MSI-X block.
- Register addresses, base indexes, and address-block offsets are not available from this chunk alone; they must be resolved from `nbio_4_3_0_offset.h` and surrounding AMDGPU register access code.
- Actual programming paths for the visible masks are outside this header. The direct consumers include the header, but the chunk itself does not show which fields are actively used by NBIO 4.3.0 initialization, SMU PPT logic, SR-IOV setup, reset handling, or interrupt paths.
- The generated-empty/comment-only register headings need cross-file or later-source confirmation before concluding whether they are intentionally reserved, unsupported in NBIO 4.3.0, or represented by address-only macros in the matching offset header.
