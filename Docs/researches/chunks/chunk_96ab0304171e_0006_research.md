# Chunk Research: chunk_96ab0304171e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 12736-14663

## Scope

This chunk is the final slice of the generated NBIO 2.3 register-offset header. It starts inside the `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` PCIe configuration-space block and continues through complete VF13-VF30 config blocks, shadow PCI bridge config registers, system/indirect MMIO aliases, RCC strap and PCIe control registers, BIF doorbell/mailbox/HDP flush registers, GDC bridge registers, graphics MSI-X table registers, and the file's closing `#endif`.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or inline logic. Its API surface is 1,798 visible `#define` constants mapping generated register names to absolute config/MMIO addresses.

## APIs And Data Defined

- The main public API is `#define` constants named mostly with `cfg` prefixes. Unlike earlier `mm...` offset macros in this file, this tail chunk uses absolute config/MMIO-style addresses such as `0xfffe1030c070`, `0xfffe30000004`, and `0x30303870`.
- Lines 12736-12783 finish the VF12 PCIe configuration block. Because the chunk begins mid-block, only the VF12 capability and extended-capability tail is visible: link capability/control/status, PCIe capability 2 registers, MSI/MSI-X registers, vendor-specific capability registers, advanced error reporting, ATS, and ARI.
- Lines 12786-14277 define complete PCIe config-space views for VF13 through VF30. Each complete VF block has 79 macros and advances by `0x1000` in base address, from `0xfffe1030d000` for VF13 through `0xfffe1031e000` for VF30.
- Each complete VF block follows the same register layout: standard PCI config header fields, BARs, ROM/capability/interrupt fields, PCIe capability registers, MSI and MSI-X capability registers, vendor-specific capability registers, AER status/mask/severity/header-log registers, TLP prefix log registers, ATS capability/control, and ARI capability/control.
- The MSI capability aliases intentionally map different names to the same address depending on 32-bit versus 64-bit interpretation. For example, each VF has `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at the same address, `MSI_MASK` and `MSI_MSG_DATA_64` at the same address, and `MSI_MASK_64` and `MSI_PENDING` at the same address.
- Lines 14280-14294 define the `nbio_nbif0_rcc_shadow_reg_shadowdec` bridge-shadow registers at `0xfffe30000000`, including command, BAR, bus/latency, IO/memory/prefetchable windows, bridge control/IRQ, and SUC index/data registers.
- Lines 14297-14360 define config-address aliases for PF MM index/data access, SYSDEC indirect access, BIOS scratch registers, BIF interrupt controls, GFX MMIO register CAM mappings, and duplicated SYSHUB index/data aliases.
- Lines 14363-14402 define RCC strap registers for BIF, DEV0 port straps, EPF0 straps, and EPF1 straps.
- Lines 14404-14465 define endpoint and downstream PCIe control/status registers, including EP/DN scratch, control, interrupt, RX/TX, bus/config, LTR, DPA substate allocation bytes, PME, requester ID, error control, link speed, and strap registers.
- Lines 14468-14516 define RCC PF/VF and device-level registers for error logging, doorbell aperture enable, config memory size/reserved fields, IOV function identity, reset, BACO, VDM, margining, GPUIOV, peer ranges, bus/config aperture sizing, XDMA, feature controls, bus numbering, host bus capture, peer FB offsets, devfunc lists, link control, requester-ID restore, LTR switch control, and MH arbitration.
- Lines 14519-14583 define BIF BX registers for straps, MM indirect access, bus control, scratch, reset, interrupts, clock request pads, doorbell control/interrupts, FB enable, transaction-pending status, BACO timers, memory type, GFX address LUT entries, HDP flush remap controls, BIF ring buffer state, mailbox index, MP1 interrupt control, GPUIOV config sizes, and pad controls.
- Lines 14586-14609 define PF-only BIF registers for BME status, atomic error log, doorbell self-ring GPA aperture, HDP coherency flush, GPU HDP flush request/done, PF transaction-pending status, LUT bypass, and mailbox transmit/receive/control/interrupt/VMHV registers.
- Lines 14612-14640 define GDC/A2S/S2A and NGDC registers for A2S controls, completion-buffer and tag allocation, SDP port control, SHUB interface control, MGCG, doorbell ranges for SDMA/IH/MMSCH/ACV, doorbell fence control, and NGDC power-gating master/slave controls.
- Lines 14643-14661 define four graphics MSI-X vector entries, each with low/high address, message data, and control registers, plus the GFX MSI-X pending-bit array at `0x30343000`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time token substitution by C preprocessor consumers.

Typical consumption is:

1. AMDGPU/NBIO code includes `nbio_2_3_offset.h` and a matching mask/shift header.
2. Register-access macros or tables reference names such as `cfgRCC_BUS_CNTL`, `cfgBIF_DOORBELL_CNTL`, or `cfgBIF_CFG_DEV0_EPF0_VF20_1_PCIE_AER...`.
3. MMIO/config access helpers use the numeric address directly or combine it with access-method knowledge for config, indirect, or PF/VF-specific register spaces.
4. Hardware state changes happen in the consumer code, not here.

The repeated VF layout creates an implicit indexing pattern for SR-IOV virtual functions, but this header does not provide loops or computed macros. Consumers must choose the exact VF-specific macro name or use generated tables elsewhere.

## State And Data Effects

- This chunk has no mutable software state and performs no hardware reads or writes.
- The constants describe hardware-address state. Consumers can affect PCIe VF config state, MSI/MSI-X programming, AER/ATS/ARI capability handling, RCC straps/configuration, doorbells, HDP flush state, mailbox state, peer/host bus addressing, GPUIOV sizing, BACO/reset controls, GDC doorbell routing, and graphics MSI-X vectors.
- Duplicate numeric addresses are part of the hardware contract in several places, especially MSI 32-bit/64-bit overlays and SYSHUB index/data aliases. A duplicate-value scan is not sufficient to identify errors.
- The file closes at line 14663. This chunk is syntactically complete with respect to the include guard close, but it is not semantically standalone because it begins in the middle of VF12's address block.

## Dependencies

- The chunk depends on the generated ASIC register database for NBIO 2.3; there is no local derivation of these numbers.
- Consumers depend on exact macro spelling. Token-pasting patterns and register tables generally cannot tolerate renames, changed suffix ordering, or instance-number drift.
- Field meanings are external to this offset header and are normally supplied by the matching NBIO 2.3 mask/shift header and by PCI/PCIe architectural definitions for config-space fields.
- Runtime access semantics depend on AMDGPU register helpers that know whether a value is MMIO, indirect-index/data, config-space, PF-only, VF-specific, or shadow-register backed.
- Earlier chunks of this same file define the include guard, the preceding MMIO/config blocks, complete VF0-VF11 blocks, and the beginning of VF12.

## Risks And Invariants

- Register-map fidelity is the central invariant. A single wrong address can redirect register access to unrelated hardware, which is especially risky for reset, BACO, doorbell, HDP flush, mailbox, and MSI-X programming registers.
- VF blocks are highly regular but not computed. Copy/paste or generator drift in one VF block would compile successfully while only breaking that virtual function.
- The requested range starts at VF12 `LINK_CAP`, so any per-VF completeness check must treat VF12 as a cross-chunk continuation rather than a malformed local block.
- Complete VF13-VF30 blocks should retain the same 79-register shape and `0x1000` base stride. Any missing, extra, or non-strided entry is suspicious unless justified by the hardware database.
- MSI aliasing must be preserved. The same address intentionally has multiple macro names for 32-bit and 64-bit MSI layouts.
- Some addresses are byte/word-granular within PCI config space, not only 32-bit-aligned MMIO registers. Consumers must use access widths appropriate to the field.
- PF-only BIF and RCC registers share the `0x30300000` base-address family with broader BIF/GDC blocks. Access control and virtualization context matter; using PF-only registers from a VF path would be a behavioral bug even though the macro is globally visible.
- The generated file ends here. Any manual edit must preserve the final `#endif` for `_nbio_2_3_OFFSET_HEADER`.

## Unresolved Cross-Chunk References

- The first part of `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`, including VF12's standard config header and BAR/capability-pointer fields, is in the previous chunk.
- VF0-VF11 and earlier BIF/RCC/NBIO register families are outside this chunk, so this report cannot confirm full-file consistency of all SR-IOV VF blocks.
- The matching NBIO 2.3 mask/shift header is outside this chunk; bit-level meanings and access-width requirements cannot be verified from these offsets alone.
- Consumer call sites that program these registers are outside this header, so this chunk does not reveal which macros are actively used by Linux for this ASIC.
- The source generator and authoritative register database are not present in this chunk, so reserved gaps, aliases, and block ordering are treated as generated hardware-contract details rather than locally provable design choices.
