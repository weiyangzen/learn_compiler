# Chunk Research: chunk_da0b2f7f81a1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Line range: 1-2493

## Scope

This chunk is the opening portion of the generated NBIF 6.3.1 register-offset header. It contains the AMD/MIT license, the include guard `_nbif_6_3_1_OFFSET_HEADER`, and macro-only register metadata for NBIF PCIe configuration space, BIF/RCC/GDC MMIO blocks, and the beginning of the expanded `reg*` config-space definitions.

Within lines 1-2493 there are 2362 `#define` entries: 1052 `cfg*` byte-offset macros, 655 `reg*` register-index macros, 654 matching `*_BASE_IDX` macros, and the include guard define. No functions, structs, enums, storage definitions, inline helpers, or preprocessor conditionals beyond the guard appear in this chunk.

## APIs and Exports

The exported interface is entirely preprocessor constants consumed by AMDGPU/display code and by companion register mask/shift headers. The visible naming layers are:

- `cfg*` constants, which expose PCI configuration-space byte offsets relative to an address block whose comment shows base address `0x0`.
- `reg*` constants, which expose SOC15-style register indices suitable for access helpers such as `SOC15_REG_OFFSET`.
- `*_BASE_IDX` constants paired with most `reg*` constants, selecting the NBIO base index used by SOC15 register address computation.

The first config-space layer covers:

- `cfgIRQ_BRIDGE_CNTL` for `nbif_bif_cfg_dev0_rc_bifcfgdecp`.
- `cfgBIF_CFG_DEV0_EPF0_*` physical function 0 config offsets, including PCI identity/header fields, BARs, power management, PCIe capability structures, MSI/MSI-X, AER, SR-IOV, ACS, PASID, LTR, ARI, 16GT/32GT link controls, lane equalization, margining, DPA, power budget, and resizable VF BAR capabilities.
- `cfgBIF_CFG_DEV0_EPF0_VF0_*` through `VF7_*` virtual-function config offsets. Each VF block repeats a smaller subset: PCI identity/header fields, BARs, PCIe/link capabilities, MSI/MSI-X, vendor-specific capability, AER header/log fields, TLP prefix logs, and ARI capability. `VF0` is later repeated in the `reg*` layer at the end of this chunk.
- `cfgBIF_CFG_DEV0_EPF1_*` endpoint function 1 config offsets, similar to EPF0 but without every 16GT/32GT/margining item visible in EPF0.

The MMIO-style `reg*` layer starts after the config offsets and covers these address blocks before returning to config-space `reg*` definitions:

- `regBIF_BX_PF0_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, and matching RSMU index/data registers in `nbif_bif_bx_pf_SYSPFVFDEC`.
- `regBIF_BX0_PCIE_INDEX`, `PCIE_DATA`, `PCIE_INDEX2`, `PCIE_DATA2`, high-index registers, BIOS/SBIOS/driver/firmware scratch registers, interrupt controls, and GFX MMIOREG CAM remap controls in `nbif_bif_bx_SYSDEC`.
- RCC downstream, downstream-port, endpoint, device, EPF0 MSI-X vector, and strap registers, including PCIe control/status, error, link-speed, DPA allocation, IOV, peer FB offsets, bus-number lists, and requester-ID restore controls.
- BIF reset, interrupt, doorbell, HDP flush/coherency, BACO, ring-buffer, mailbox, pad-control, and transaction-pending registers.
- GDC and GDC S2A doorbell/control/status registers.
- Config-space `regIRQ_BRIDGE_CNTL`, then `regBIF_CFG_DEV0_EPF0_*` for physical function 0, and the beginning of `regBIF_CFG_DEV0_EPF0_VF0_*`.

Search within the repository shows this header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`; the visible `regBIF_BX0_PCIE_INDEX` family is also used through NBIO access helpers in AMDGPU source files.

## Address Blocks and Line Map

The chunk's generated block comments are the main organization mechanism:

- Lines 27-31: root-complex config byte offset, 1 define.
- Lines 32-286: EPF0 config byte offsets, 251 defines.
- Lines 287-942: EPF0 VF0-VF7 config byte offsets, 78 defines per VF block.
- Lines 943-1122: EPF1 config byte offsets, 176 defines.
- Lines 1123-1876: MMIO register-index blocks for BIF, RCC, and GDC, each `reg*` paired with `*_BASE_IDX`.
- Lines 1877-1882: root-complex config register-index form of `IRQ_BRIDGE_CNTL`.
- Lines 1883-2388: EPF0 config register-index form, 502 defines because each functional register gets a `*_BASE_IDX`.
- Lines 2389-2493: start of EPF0 VF0 config register-index form, ending mid-block at `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64`.

The chunk ends before the VF0 `*_BASE_IDX` for `MSI_PENDING_64` and before the remaining VF0/VF1+ register-index definitions, so the last address block is incomplete in this chunk.

## Control Flow

There is no runtime control flow. Compile-time flow is limited to the include guard:

1. If `_nbif_6_3_1_OFFSET_HEADER` is not defined, the header body is emitted.
2. The guard macro is defined.
3. All register constants become visible to the translation unit.

Operational behavior is delegated to users of the constants. For example, SOC15 access macros can combine a `reg*` value and its `*_BASE_IDX` with an IP block instance, while PCI config helpers may use `cfg*` byte offsets for config-space addressing.

## State and Data Model

The only state represented here is hardware address metadata:

- `cfg*` constants are byte offsets inside PCI configuration-space address blocks. Multiple symbolic fields can intentionally share an offset when subfields occupy the same DWORD or when 32-bit and 64-bit MSI layouts alias, such as MSI message data/mask/pending offsets.
- `reg*` constants are register numbers/indices, not C variables. Config-space `regBIF_CFG_DEV0_EPF0_*` values start at `0x10000`; `regBIF_CFG_DEV0_EPF0_VF0_*` values visible here start at `0x18000`.
- `*_BASE_IDX` values identify the register base segment. Visible values include `0` and `1` for SYS/PF index/data windows, `2` for many BIF/RCC/GDC blocks, `3` for EPF0 MSI-X vector table/PBA registers, and `5` for config-space register-index mappings.

The apparent duplicate names across layers are intentional only where prefixes differ: `cfgBIF_CFG_DEV0_EPF0_VENDOR_ID` is the byte offset `0x0000`, while `regBIF_CFG_DEV0_EPF0_VENDOR_ID` is the register index `0x10000` with base index `5`.

## Dependencies and Integration

This file depends on no other header in this chunk and introduces no type-level dependency. Its consumers depend on naming consistency with:

- AMDGPU SOC15 register access helpers, which expect `reg*` and `*_BASE_IDX` naming conventions.
- Companion ASIC register headers for masks/shifts and possibly default values.
- Generated register specs from AMD hardware databases, because many constants correspond directly to PCIe capability layout, NBIF/BIF/RCC/GDC register maps, and virtualization/doorbell/mailbox registers.

Any code using this chunk must choose the correct layer. `cfg*` byte offsets are not interchangeable with `reg*` register indices. Similarly, using a `reg*` value without the matching `*_BASE_IDX` can target the wrong NBIO aperture.

## Risks

- The file is generated and dense; manual edits can silently break hardware addressing. Small numeric mistakes would compile cleanly and fail only at runtime on affected ASICs.
- Aliased offsets are common and look suspicious in isolation. Examples include PCI header subfields sharing DWORD offsets and MSI 32-bit/64-bit layout aliases. Validation should distinguish intentional aliases from accidental duplicates.
- The EPF0/VF/EPF1 blocks are highly repetitive. Copy/paste or generator-template drift could produce one VF/function with an inconsistent offset set while nearby blocks look correct.
- The line range ends in the middle of the `regBIF_CFG_DEV0_EPF0_VF0_*` block. Any whole-file analysis must merge continuation chunks before judging completeness or duplicate/missing macros.
- Base index values are semantically important but not explained in this header. Consumers must rely on SOC15 base-index tables elsewhere in the AMDGPU tree.
- The config-space `reg*` values compress byte offsets into DWORD register indices, so byte-sized fields share the same register index. Code that needs bit positions must use companion mask/shift definitions or PCI config access semantics.

## Unresolved Cross-Chunk References

- The include guard close is outside this chunk, so full header balance is unresolved here.
- The `regBIF_CFG_DEV0_EPF0_VF0_*` block continues after line 2493; its trailing `*_BASE_IDX`, remaining MSI/MSI-X/vendor/AER/ARI entries, and later VF blocks are outside this chunk.
- Full `reg*` mappings for EPF1 and additional VF blocks are not visible in this line range.
- Companion mask/shift headers, generation provenance, and SOC15 base-index tables are external to this chunk and are needed to interpret individual field bits and base-index meanings.
- Runtime users in `nbif_v6_3_1.c`, `dcn401_resource.c`, and NBIO helper files determine which constants are exercised for this ASIC; this chunk alone only exposes the constants.
