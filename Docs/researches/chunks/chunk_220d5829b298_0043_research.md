# Chunk Research: chunk_220d5829b298_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 103438-105872

## Scope

This chunk is a generated NBIO 2.3 shift/mask header segment for PCI/PCIe configuration-space bitfields. It contains only C preprocessor `#define` constants and register-block comments; there are no functions, structs, enums, inline helpers, executable statements, or local storage.

The requested range starts in the middle of `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK`, at the first visible uncorrectable-error mask shift for `DLP_ERR_MASK`. It then finishes the remaining VF6 PCIe AER, ATS, and ARI field definitions. The main body covers complete repeated address blocks for `VF7`, `VF8`, and `VF9` under `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`. The final part begins the `VF10` address block and stops inside `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, after `CAPTURED_SLOT_POWER_SCALE_MASK` and before the later `FLR_CAPABLE_MASK` and following VF10 registers.

Within this range there are 2,139 visible `#define` lines. Prefix counts are: 182 definitions for the tail of `VF6`, 693 each for complete `VF7`, `VF8`, and `VF9` blocks, and 162 for the beginning of `VF10`.

## APIs And Data Defined

The API surface is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bitmask for that same field, mostly as `L`-suffixed hexadecimal constants.
- Register grouping comments such as `//BIF_CFG_DEV0_EPF0_VF7_1_DEVICE_CNTL` identify each logical PCI config register, but do not define symbols themselves.
- Address-block comments identify repeated virtual-function configuration blocks, for example `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` through `vf10_bifcfgdecp`.

Major register families visible in this chunk:

- Tail of `VF6` PCIe AER: uncorrectable error mask/severity, correctable error status/mask, advanced error capability/control, four TLP header-log registers, four TLP-prefix log registers, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.
- Full `VF7`, `VF8`, and `VF9` PCI conventional header fields: vendor/device IDs, command/status, revision/class/interface bytes, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Full `VF7`, `VF8`, and `VF9` PCIe capability fields: PCIe capability list/header, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- Full `VF7`, `VF8`, and `VF9` MSI/MSI-X fields: MSI capability list, message control, message address/data, mask and pending registers including 64-bit variants, MSI-X capability list, message control, table, and PBA fields.
- Full `VF7`, `VF8`, and `VF9` vendor-specific and AER fields: vendor-specific enhanced capability list/header/data registers; AER enhanced capability list; uncorrectable status/mask/severity; correctable status/mask; AER capability/control; TLP header and prefix logs.
- Full `VF7`, `VF8`, and `VF9` ATS/ARI fields: ATS enhanced capability list, ATS capability/control, ARI enhanced capability list, ARI capability, and ARI control.
- Beginning of `VF10`: conventional PCI header fields through PCIe capability header and the visible part of device capability fields.

The macros describe standard PCI/PCIe concepts including command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`), status bits (`CAP_LIST`, target/master abort, SERR, parity), payload/read-request sizing, relaxed ordering, extended tags, FLR, link speeds/widths, ASPM/clock/slot/link training fields, MSI vector count and maskability, MSI-X table/PBA BIR and offset fields, AER error status/masking/severity, ECRC controls, ATS translation enable/STU, and ARI function-group controls.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data consumed by register access code elsewhere.

The typical consumer flow is indirect:

1. NBIO 2.3 code includes `nbio_2_3_offset.h` for register addresses and this `nbio_2_3_sh_mask.h` header for fields.
2. AMDGPU/NBIO helper macros token-paste register and field names into the generated `__SHIFT` and `_MASK` macro names.
3. Write paths clear a masked field, shift the caller value by the corresponding shift constant, and write the resulting value through MMIO/SMN/config-space helpers.
4. Read paths mask and shift register values to decode PCIe status, capability, interrupt, error-reporting, ATS, or ARI state.

The control-flow effect is therefore hardware-facing but indirect: these definitions decide which bits the executable driver code reads, writes, masks, or preserves.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. State effects occur only in consumers that use these macros with register read/write helpers.

Consumer writes can affect VF PCI command enablement, bus mastering, interrupt disable state, PCIe error reporting enable bits, relaxed ordering/no-snoop behavior, max payload/read request size, function-level reset initiation, link-control flags, MSI/MSI-X configuration, AER masks/severity, ECRC controls, ATS ATC enablement/STU, and ARI group-control bits.

Consumer reads can observe VF identity/class/header values, status/error flags, BAR contents, capability-list pointers, PCIe device/link capability and status, MSI/MSI-X table and pending state, AER uncorrectable/correctable status, logged TLP headers/prefixes, ATS capability, and ARI capability state.

For `VF7`, `VF8`, and `VF9`, the block layout is highly regular and appears complete within this chunk. For `VF6` and `VF10`, the range is partial: VF6 state begins before this chunk, and VF10 device capability continues after it.

## Dependencies

- The paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk provides bit positions and masks, not register addresses.
- The paired reset/default data for this ASIC register set is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct in-tree includers of both `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` include the matching NBIO 2.3 offset header but not this shift/mask header directly in the visible include list.
- Similar NBIO generated headers, especially `nbio_6_1_sh_mask.h`, contain analogous VF field families and can help compare generated layout patterns, but they are separate ASIC contracts and should not be substituted for this file.

## Risks And Invariants

- Exact macro names, shifts, and masks are the contract. Consumers commonly rely on token-pasting conventions, so spelling, double underscores, and suffixes are ABI-like inside the driver source.
- Shift/mask pairs must stay synchronized. A single incorrect mask or shift can cause a read-modify-write path to alter adjacent PCIe capability, MSI, AER, ATS, or ARI bits.
- The repeated `VF7`/`VF8`/`VF9` blocks are structurally similar but not interchangeable at the symbol level. Copying a macro from one VF prefix into another context would target the wrong generated register name.
- AER fields use very similar status, mask, and severity names. Mixing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros can compile in some token-paste contexts while changing error reporting behavior.
- MSI/MSI-X fields have nearby 32-bit and 64-bit variants (`MSI_MSG_DATA`, `MSI_MSG_DATA_64`, `MSI_MASK`, `MSI_MASK_64`, pending variants). Selecting the wrong variant can decode or program the wrong config register.
- ATS and ARI capability/control fields are virtualization-sensitive. Incorrect `ATC_ENABLE`, `STU`, or ARI function group bits can affect translation caching and alternative routing interpretation for virtual functions.
- The chunk starts and ends mid-register-family. Treating it as standalone complete coverage would miss the preceding part of VF6 AER and the following part of VF10 PCIe capability/control/status definitions.
- These generated headers should normally be regenerated from the ASIC register database rather than edited by hand.

## Unresolved Cross-Chunk References

- Lines before 103438 contain the start of `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK`, including its comment and any fields before `DLP_ERR_MASK`; they also contain the earlier VF6 conventional, PCIe capability, MSI/MSI-X, vendor-specific, and AER status definitions.
- Lines after 105872 contain the remainder of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, beginning with `FLR_CAPABLE_MASK`, then VF10 device control/status, link fields, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- Absolute register addresses and address-space details are unresolved in this chunk and must be taken from `nbio_2_3_offset.h` and any generated register-list macros that include it.
- Runtime semantics are inferred from PCI/PCIe field names and generated grouping; actual programming sequences are in NBIO, SR-IOV/MxGPU, SMU power-management, and possibly display resource code outside this range.
- Hardware reset values and whether fields are read-only, write-one-to-clear, sticky, or reserved are not fully encoded in this shift/mask slice; defaults and hardware documentation/source database are outside this chunk.

