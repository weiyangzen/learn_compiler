# Chunk Research: chunk_2c2da0143821_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 5622-8354

## Scope

This chunk is the middle of the `//MASK` section of a generated AMD NBIF 6.1 register bitfield header. It contains 2005 C preprocessor `#define` constants, all following the generated naming pattern `REGISTER__FIELD__MASK`, plus address-block comments that group masks by hardware register block. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible hardware domains are PCIe enhanced capability/configuration fields, GPUIOV vendor-specific capability fields, bridge/shadow config fields, GDC and SION arbitration/QoS controls, SYSHUB clock-domain and QoS controls, GDC RAS/reset controls, BIF system and PF/VF control registers, downstream/root-complex/endpoint PCIe controls, MSI-X table fields, and multiple RCC strap register families. The chunk starts at `PCIE_BAR4_CAP` after `PCIE_BAR1` through `PCIE_BAR3` masks from the previous chunk, and it ends mid-register at `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`.

## APIs And Data Definitions

- Public API surface: preprocessor constants consumed by AMDGPU/NBIF code for register field extraction, insertion, and read-modify-write operations. The macros are compile-time numeric masks, not callable APIs.
- Macro style: each field mask names a register, a field, and the `__MASK` suffix. The matching `__SHIFT` definitions are earlier in the same header, before the `//MASK` marker around line 5151. Register offsets/addresses live in companion generated headers such as `nbif_6_1_offset.h`.
- PCIe capability masks at lines 5622-5966 cover BAR4-BAR6 resize/capability fields, power budget and DPA fields, PCIe 3 secondary/equalization lane fields for lanes 0-15, ACS/ATS/Page Request/PASID/TPH/Multicast/LTR/ARI/SR-IOV fields, and VF BAR/page-size/migration-array fields.
- GPUIOV vendor-specific masks at lines 5967-6158 cover VSEC list/header fields, SR-IOV shadow, interrupt enable/status bits, reset control, hypervisor-to-VF mailbox dwords, context/total-FB/offset fields, VF0-VF15 framebuffer aperture pairs, and per-engine scheduling dwords for UVD, VCE, and GFX.
- Config/shadow/indirect access masks at lines 6161-6298 cover bridge config fields such as secondary/subordinate bus numbers, I/O and memory limits, slot capability/control/status, SSID capability, shadow command/base/limit fields, and SUC/SUM index/data windows.
- GDC/SION/SYSHUB masks at lines 6301-6938 cover A2S controls, doorbell ranges, SION credit/burst/timeslot allocation for client lanes CL0-CL5, SION global controls, SYSHUB deep-sleep/clock-gating/idle timers, DMA QoS controls for SOCCLK and SHUBCLK domains, and GDC RAS leaf controls.
- Reset/system/BIF masks at lines 7020-7638 cover SHUB FLR/link/hard/soft resets, SBIOS/BIOS scratch registers, BIF interrupt controls, GFX MMIO CAM remapping, PF/VF indexed MMIO windows, downstream and endpoint PCIe control registers, BIF bus/reset/clock/doorbell/performance/BACO controls, VDDGFX bounds, HDP flush remap controls, ring buffer/mailbox registers, GPUIOV config sizes, strap write control, and pad controls.
- RCC/root-complex masks at lines 7639-7806 cover RCC BACO/reset/VDM, peer ranges, bus/config controls, XDMA aperture, feature control, bus number and devfunc lists, link controls, LTR switch control, multi-host arbitration, and GFX MSI-X vectors/PBA.
- Strap masks at lines 7807-8354 cover direct `RCC_DEV0_*` strap registers, direct `RCC_DEV0_EPF0/EPF1_*` endpoint-function straps, PF/VF mailbox and HDP coherency fields, internal `RCCSTRAPRCCSTRAP_RCC_DEV0_*` strap mirrors, direct `RCC_DEV1_PORT_STRAP*`, and the beginning of internal `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP*`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants to translation units that include this header; later C code supplies the control flow by reading registers, masking fields, shifting values with paired `__SHIFT` macros, and writing modified register values back to hardware.

The only ordering visible here is generated declaration order. Comments group masks by register and address block, and consumers rely on names rather than declaration order. Repeated register families such as lane equalization, SION client lanes, DMA QoS lanes, GPUIOV VF apertures, MSI-X vectors, and RCC strap registers are generated as fixed sets with mostly repeated bit layouts.

## State And Data Flow

- The state represented by these constants is hardware state in NBIF/PCIe/RCC/GDC/SYSHUB registers. The header does not store or mutate state itself.
- Masks encode field width and bit location. Single-bit fields use one-bit masks such as `0x00000001L`; packed fields use contiguous multi-bit masks such as BAR sizes, bus numbers, port/function identifiers, aperture sizes, latency values, and supported feature encodings.
- Correct data flow requires pairing a mask from this chunk with the corresponding shift macro from the earlier part of this file. Typical users compute `(reg & FIELD__MASK) >> FIELD__SHIFT` for reads or `(value << FIELD__SHIFT) & FIELD__MASK` for writes.
- Several families represent interrupt or mailbox state (`PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_*`, `EP_PCIE_INT_*`, `MAILBOX_*`, `BIF_VMHV_MAILBOX`). These masks define which bits can be tested or set, but the semantics of clear-on-write, sticky status, ownership, or ordering are outside this header.
- Reset, FLR, BACO, HDP flush, doorbell aperture, and strap fields describe hardware lifecycle and configuration state. Misuse in consuming code can change power, reset, virtualization, MMIO aperture, or PCIe advertised-capability behavior.

## Dependencies

- Same-file dependencies: matching `__SHIFT` macros for these registers are defined earlier in `nbif_6_1_sh_mask.h`; this chunk is incomplete without them.
- Companion generated headers: register offsets and instance addressing are expected from nearby NBIF 6.1 generated headers, especially `nbif_6_1_offset.h`; reset/default values may live in other generated ASIC register headers.
- Consumer dependencies: AMDGPU code normally includes these masks through ASIC-specific NBIF headers and combines them with low-level register access helpers/macros such as `RREG32`, `WREG32`, `REG_SET_FIELD`, or equivalent local helpers.
- Hardware dependencies: the constants encode AMD NBIF 6.1 register layout and PCIe capability layout. They are meaningful only for ASICs/register blocks matching this generated header.
- Naming dependencies: many repeated masks intentionally share field names across direct, shadow, downstream, endpoint, and internal strap register namespaces. Consumers must choose the correct register namespace, not just a similar field name.

## Risks And Edge Cases

- Generated-file risk: manual edits to masks can desynchronize the header from hardware specs, generated offsets, shift macros, and sibling ASIC headers. Regeneration can also overwrite local fixes.
- Boundary risk: this chunk starts after BAR1-BAR3 masks and ends before the final bit of `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` plus following EPF0 strap registers, so partial-family reasoning from this chunk alone can miss adjacent fields.
- Mask/shift mismatch risk: masks in this range depend on earlier `__SHIFT` values. A consumer using a mask with the wrong shift macro or wrong register namespace will silently produce incorrect bitfield values.
- Register-family confusion: similar PCIe and RCC strap fields appear in direct, downstream, endpoint, PF, PF/VF, and internal mirror blocks. The same feature name can have different register ownership or side effects depending on the namespace.
- Width/truncation risk: masks are suffixed with `L`; on supported Linux build targets this is adequate, but consumers should still use 32-bit register types consistently because all visible masks describe 32-bit fields.
- Reserved and side-effect fields: some masks cover reserved bits, interrupt status bits, reset triggers, flush requests, and mailbox/control bits. The header cannot express write-one-to-clear, read-only, sticky, or reserved-bit preservation rules; consumers must get those from hardware documentation or existing driver patterns.
- Virtualization and aperture risk: GPUIOV, SR-IOV, PASID, ATS, page request, doorbell, VF BAR, and mailbox masks configure isolation, address translation, and VF-visible resources. Incorrect writes can affect guest isolation or device enumeration.
- Power/reset risk: BACO, deep-sleep, clock-gating, FLR, link reset, and hard/soft reset masks are high-impact controls. The masks alone do not document required sequencing, delays, or polling conditions.

## Unresolved Cross-Chunk References

- Previous chunk: includes the beginning of the mask section, including `PCIE_BAR1_CAP`, `PCIE_BAR1_CNTL`, `PCIE_BAR2_*`, and `PCIE_BAR3_*` masks that form the same BAR capability family as this chunk's BAR4-BAR6 fields.
- Earlier same file: all `__SHIFT` definitions for the registers in this chunk precede the `//MASK` section. Any merged report should connect these masks to their paired shifts.
- Next chunk: continues `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` with `STRAP_PASID_PRIV_MODE_SUPPORTED_DEV0_F0`, then defines additional EPF0 strap3/strap4/strap5/strap8 and subsequent register families. The field set for `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` is incomplete at the requested end line.
- Companion-file references: offsets, register address spaces, and any defaults/reset values are not visible in this chunk and must be resolved from neighboring generated NBIF 6.1 headers.
- Behavioral references: actual read/write sequencing, polling loops, reset ordering, interrupt handling, and virtualization policy are implemented in AMDGPU source files outside this generated mask header.
