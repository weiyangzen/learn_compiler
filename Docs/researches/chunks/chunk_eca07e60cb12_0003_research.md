# Chunk Research: chunk_eca07e60cb12_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 4860-7357

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 register-offset header. It contains C preprocessor constants for AMD NBIO/NBIF/BIF/RCC PCIe-related registers and their paired `*_BASE_IDX` address-segment selectors.

The range is data-only header content. It has no structs, functions, inline helpers, enums, executable statements, include guard boundaries, or runtime logic. It starts inside the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` register block, at `regBIF_CFG_DEV0_RC0_MEM_BASE_LIMIT`, and ends inside `nbio_nbif0_bif_misc_bif_misc_regblk`, at `regBIFC_GSI_CNTL_BASE_IDX`.

Visible complete and partial address blocks include:

- Partial `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, base `0x10100000`: 168 visible Dev0 PCIe root-complex config-space dword-offset macros from memory/window registers through PCIe lane margining status.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base `0x10101000`: 185 Dev1 root-complex config registers.
- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base `0x10102000`: 185 Dev2 root-complex config registers.
- BIF/BX system and PF windows at base `0x10120000`: indexed MMIO registers, scratch/doorbell-style registers, bus-number decoding, GFX MMIO aperture/CAM controls, BME status/control, virtual function controls, FLR controls, and mailbox registers.
- RCC strap and port-control blocks for BIFDEC1 at base `0x10120000`: `RCC_STRAP1`, `RCC_EP_DEV0_1`, `RCC_DWN_DEV0_1`, `RCC_DWNP_DEV0_1`, and `RCC_DEV0_1`.
- Internal RCC strap block at base `0x10100000`: a large repeated strap register group for ports/devices/functions, including Dev0/Dev1/Dev2 port straps and EPF straps.
- RCCPORTDEC blocks for Dev0, Dev1, and Dev2 at bases `0x10131000`, `0x10131200`, and `0x10131400`: each has common RCC, endpoint, downstream, and downstream-port register subsets.
- Partial NBIF miscellaneous block at base `0x10100000`: NBIF strap BIOS control, interrupt-line control, BIFC misc/control/error/performance/DMA-attribute registers through `regBIFC_GSI_CNTL`.

## APIs And Data Defined

- The chunk defines 2,398 preprocessor macros: 1,199 register-offset macros and 1,199 paired `*_BASE_IDX` macros.
- All visible `*_BASE_IDX` definitions use value `5`, meaning consumers must combine these offsets with base segment index 5 in the generated NBIO base-address table.
- Public macro names use the generated `reg...` convention, for example `regBIF_CFG_DEV1_RC0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `regBIF_BX1_PCIE_INDEX`, `regRCC_STRAP2_RCC_DEV1_PORT_STRAP0`, `regRCC_EP_DEV2_EP_PCIE_CNTL`, and `regBIFC_DMA_ATTR_OVERRIDE_DEV2_F6_F7`.
- Numeric values are register offsets or encoded generated offsets. The root-complex config blocks use compact dword offsets such as `0x0008`, `0x001a`, and `0x00ec`; BIF/BX, RCC, and BIFC blocks use larger offsets such as `0x8800`, `0x8d4a`, `0xc548`, and `0xe829`.
- Several macro names intentionally share the same numeric offset because they refer to subfields or aliased PCI config dwords. Examples visible in this chunk include device control/status sharing `0x0018`, link control/status sharing `0x001a`, MSI address/data aliases, DPA substate allocation aliases, and equalization or lane-status pairs packed into common dwords.
- Dev1 and Dev2 root-complex config definitions mirror the Dev0 shape: standard PCI/PCIe capability registers, MSI and MSI map capabilities, vendor-specific and VC enhanced capability registers, AER registers, secondary PCIe capability, link/lane equalization, lane margining, ACS, ARI, PASID, ATS, PRI, TPH requestor, DPC, and L1 PM substates.
- RCC endpoint and downstream blocks expose per-port PCIe controls such as scratch, main control, interrupt control/status, RX/TX controls, bus/config controls, LTR controls, strap registers, DPA capability/control/allocation, PME control, requester ID, error control, link-speed control, and link-control fields.

## Control Flow

There is no runtime control flow in this chunk. It affects the driver only when included by C sources that token-paste or directly reference these macros to build register addresses.

The typical consuming flow is:

1. An AMD GPU NBIO or display resource source includes `nbio/nbio_7_2_0_offset.h` with the matching mask/shift header.
2. Register access macros or tables reference a symbolic register name and its `reg..._BASE_IDX` companion.
3. The driver combines the offset with the base address selected by base index `5`.
4. MMIO or config-space helper code reads, writes, or updates the resulting hardware register.

Because this file is a generated offset contract, control-flow impact is indirect but high leverage. An incorrect constant can make later initialization, PCIe link management, error handling, interrupt routing, DMA attribute programming, or performance counter code operate on the wrong hardware address while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state locations for NBIO/NBIF PCIe root-complex config space, BIF/BX routing windows, RCC strap/configuration registers, endpoint/downstream-port controls, and BIFC misc/interrupt/DMA/performance registers.
- Consumer-visible hardware state includes PCI command/status and bridge windows, PCIe capabilities and link status, MSI and AER state, ACS/ARI/PASID/ATS/PRI/TPH/DPC/L1 PM capabilities, lane equalization/margining state, RCC straps, port link controls, requester ID restore, LTR controls, PME and DPA controls, BME/error logs, DMA attribute overrides, host arbitration, and GSI control.
- The paired base-index macros are part of the address data. In this chunk, the invariant is simple: every visible register macro has a visible `*_BASE_IDX` companion with value `5`.
- Shared offsets are meaningful packed-register aliases, not mutable state duplication by this header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` also include this NBIO offset header.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk supplies offsets only, while field masks and shifts live there.
- Absolute addresses depend on the generated NBIO base-address data and register-access macros used by AMDGPU/DC code. This chunk only supplies offsets and base segment indices.
- Neighbor ASIC headers such as `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbif_6_3_1_offset.h` contain similar generated maps, but NBIO 7.2.0 consumers must use this file's exact names and values.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Changing a numeric offset, base index, device instance, or prefix can silently redirect MMIO/config accesses.
- Offset and base-index macros must remain paired. In this chunk, the visible pair count is balanced, but the file range itself is not a standalone header and starts/ends inside larger address blocks.
- All visible base indices are `5`; a stray value would likely select the wrong NBIO segment even if the offset is correct.
- Token-pasting consumers require exact macro spelling. Renaming `regRCC_EP_DEV0_2_...` to match a visually similar Dev1/Dev2 pattern, or changing `_1` versus `_2` placement, can break compilation or target another port.
- Duplicate offsets are expected for PCI config dword aliases and packed fields. Automated duplicate-offset checks must account for aliases such as command/status, control/status, DPA allocations, lane equalization, and lane margining status macros.
- The Dev0/Dev1/Dev2 and BIFDEC1/RCCPORTDEC blocks are highly repetitive. Copy/paste or generator errors may be hard to spot because the shape compiles even when an instance number or base address is wrong.
- Register semantics cannot be inferred completely from offset names. Access width, write-one-to-clear behavior, strap timing, reset domain, and field meanings require the mask/shift header and hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 4860 contain the start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, including the address-block comment, base address, and earlier Dev0 root-complex config registers from vendor/device ID through I/O base/secondary status.
- Lines after 7357 continue `nbio_nbif0_bif_misc_bif_misc_regblk` with additional BIFC/NBIF miscellaneous registers beyond `regBIFC_GSI_CNTL`.
- The file's include guard, license, early `cfg...` config-space byte-offset macros, later endpoint/function config blocks, and closing `#endif` are outside this range.
- The matching `nbio_7_2_0_sh_mask.h` field definitions are outside this chunk, so bit-level behavior is unresolved here.
- The actual read/write call sites and initialization sequences in `nbio_v7_2.c` and DC resource files are outside this chunk; this report only identifies the offset API they consume.
