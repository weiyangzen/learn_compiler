## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is the beginning of an AMD GPU NBIO 4.3.0 register-offset header. It is pure preprocessor data: include guard plus `#define` constants mapping NBIO/BIF/RCC/GDC/PCIe configuration register names to offsets or absolute config-space addresses. It contains no functions, structs, inline logic, or runtime behavior.

Important symbol patterns:

- Header guard: `_nbio_4_3_0_OFFSET_HEADER`.
- Register offset macros use names like `regBIF_BX0_PCIE_INDEX`, `regRCC_DEV0_0_RCC_BUS_CNTL`, `regBIF_BX_DEV0_EPF0_VF0_MAILBOX_CONTROL`.
- Each `reg...` macro is usually paired with `reg..._BASE_IDX`, indicating which register base index/address space selector should be used by AMDGPU register access helpers.
- PCI config-space macros use `cfgPSWUSCFG0_0_*` and are absolute-looking 64-bit addresses under base `0xfffe00000000`.
- Address blocks are documented by comments such as `nbio_nbif0_bif_bx_SYSDEC`, `BIFDEC1`, `BIFDEC2`, `BIFPFVFDEC1`, `SYSPFVFDEC`, and `cfgdecp`.

The visible registers cover several NBIO-related areas: indirect PCIe index/data access, BIOS/SBIOS/driver/firmware scratch registers, interrupt controls, GFX MMIO CAM remapping, reset and bus controls, HDP coherency flush/invalidate controls, doorbell apertures, GFX address LUTs, RCC virtualization/IOV controls, peer register/framebuffer ranges, MSI-X vector tables, strap registers, GDC doorbell/status registers, and repeated per-VF register sets for VF0 through VF15.

Dependencies are implicit: this header is meant to be included by AMDGPU driver source or generated register-access headers that know how to combine a register offset with its `_BASE_IDX`. The file itself only depends on the C preprocessor. Correct use requires companion headers for bit masks/fields and driver accessors, but those are not visible in this chunk.

Integration role: this is ABI/hardware-interface source. The macro values are the contract between the driver and NBIO 4.3.0 silicon register layout. Driver code can use symbolic names instead of hard-coded offsets, while generated naming keeps register blocks, PF/VF scope, and endpoint/function identity visible.

Risks and caveats:

- Several symbols intentionally share the same offset, for example DPA substate allocation/control aliases and MSI message data variants. Consumers must rely on field definitions and access width/context, not uniqueness of offset names.
- PF and VF blocks are highly repetitive with identical offsets under different symbolic namespaces; copy/paste or generated-header drift could silently target the wrong function.
- `_BASE_IDX` is as important as the numeric offset. Using the right offset with the wrong base index can access the wrong register window.
- Config-space macros are byte-addressed-looking absolute values, unlike many `reg...` offsets that appear register-indexed; mixing access mechanisms would be dangerous.
- This chunk ends mid-definition at `cfgPSWUSCFG0_0_PCIE_MC_RCV0`, so the full header contents and closing guard are not visible here.

Study notes: treat this file as generated hardware map data. When tracing a register use, search for the exact macro name and its `_BASE_IDX` pair together. Group names encode topology: `BIF_BX` for bus interface, `RCC` for root/config control, `EPF` for endpoint physical function, `VF<n>` for virtual functions, and `GFXMSIX` for MSI-X table entries.
