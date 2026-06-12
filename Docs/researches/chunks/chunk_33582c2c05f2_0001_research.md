# Chunk Research: chunk_33582c2c05f2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 1-2714

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.9.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_7_9_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for NBIF/BIF/RCC/GDC/PCIe configuration register offsets plus companion `*_BASE_IDX` base-segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover the early NBIF system decoder, RCC downstream/downstream-port/endpoint blocks, PF system and PF/VF-facing BIF registers, NBIO/BIF control registers, RCC straps, MSI-X table offsets, GDC registers, endpoint-function PCIe config space for EPF0 and EPF1, root-complex config space, and the start of a base-indexed EPF0 PCIe config-space register map. The chunk ends inside the repeated `GPUIOV_GFX3SCH` register family at `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7`; its `_BASE_IDX` line and later `GFX3SCH_DW8`/subsequent families are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named mostly with `reg` or `cfg` prefixes.
- `reg<REGISTER>` constants define register offsets used with SOC15/NBIO register-access helpers. Most have a paired `reg<REGISTER>_BASE_IDX` constant selecting the NBIO base segment.
- `cfg<REGISTER>` constants define byte offsets within PCIe configuration space style layouts. The visible `cfgBIF_CFG_DEV0_EPF0_*`, `cfgBIF_CFG_DEV0_EPF1_*`, and generic `cfgPCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` constants generally do not have local `_BASE_IDX` partners because they are config-space offsets, not SOC15 register-address entries.
- Lines 1-2714 contain 2,626 visible `#define` directives including the include guard. The visible base selector values are `0`, `1`, `2`, `3`, `4`, and `8`; base index `8` dominates the later PCIe config-space `regBIF_CFG_*` definitions, while early NBIF/RCC/GDC blocks use indexes `0` through `4`.
- Several names intentionally share offsets because PCIe configuration registers expose multiple fields in the same DWORD or because generated aliases describe different views of the same register. Examples include endpoint MSI fields around offsets `0x00a8`/`0x00ac`/`0x00b0`, root-complex config fields that share DWORD offsets, and DPA substate allocation aliases in the RCC endpoint block.

Major visible register families include:

- NBIF system decoder and scratch/register access aliases: `regBIF_BX0_PCIE_INDEX`, `DATA`, `INDEX2`, high-index variants, SBIOS/BIOS/driver/firmware scratch registers, BIF interrupt controls for RLC/VCE/UVD, and GFX MMIO register CAM/remap controls.
- RCC downstream/downstream-port/endpoint controls: PCIe reserved/scratch/control/config/RX/bus/cfg/strap registers, link-speed/link-control fields, LTR message reporting, endpoint interrupt/status, DPA capability/control/substate allocation, PME, TX/RX, requester ID, and error controls.
- PF/system BIF control: `regBIF_BX_PF0_MM_INDEX`/`MM_DATA`, RSMU index/data aliases, NBIO reset and interrupt registers, doorbell controls, BIF framebuffer enable, transaction-pending status, BACO timers, memory type controls, GFX address LUTs, function-access controls, HDP remap/flush controls, ATOMIC/SYSTEM/GFX access control, and global RAM-init/control/status registers.
- RCC device and strap registers: RCC status, interrupt status, function/master controls, BIF ring base/size/read/write pointer and watermarks, config window sizing, XDMA range, feature controls, bus/device/function lists, peer framebuffer offsets, link controls, requester-ID restore, and port/function strap registers.
- MSI-X and PF/VF-facing registers: four GFX MSI-X vector entries plus PBA, PF BME/atomic status, self-ring doorbell aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, mailbox transmit/receive/control/interrupt registers, VMHV mailbox, and compute/memory partition capability/status registers.
- GDC registers: A2S/S2A control, tag allocation, SHUB interface control, NGDC clock/power gating, doorbell status, ATDMA miscellaneous control, and power-gating master/slave control registers.
- PCIe config-space constants for EPF0 and EPF1: standard header fields, BARs, power management, PCIe capability registers, MSI/MSI-X, advanced error reporting, TLP prefix logging, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, lane margining, and 32GT link capability/control/status registers.
- GPU IOV vendor-specific config constants: SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox, context/total-framebuffer/region fields, P2P-over-XGMI enable, VF framebuffer allocations for VF0-VF30, offset registers, UVD scheduling tables, GFX scheduling tables, and engine interrupt enable/status fields.
- Root-complex config-space register constants: type-1 header fields, bus-number and bridge windows, slot/root registers, PCIe capabilities, MSI, SSID, VC, device serial number, advanced error reporting, root error status/source IDs, DPA, ACS, resize BAR, and L1 PM substates.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor expansion by NBIO implementation code.

The typical consuming flow is:

1. NBIO 7.9 code includes `nbio_7_9_0_offset.h` and the matching `nbio_7_9_0_sh_mask.h`.
2. Register-access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_FIELD15_PREREG`, and `SOC15_REG_OFFSET` receive a symbolic `reg...` macro name.
3. The SOC15/NBIO helper infrastructure combines the selected NBIO instance, the macro's `_BASE_IDX` selector, and the offset value to derive the MMIO address.
4. The computed address is read, written, field-updated, or returned as an offset for later code.

This chunk therefore affects control flow indirectly. Incorrect offsets or base selectors can make later code program the wrong register while preserving compilation, changing NBIO initialization, PCIe indirect register access, framebuffer aperture enablement, HDP flush behavior, interrupt routing, doorbell aperture setup, partition status reporting, or PCIe config-space handling.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO and PCIe configuration addresses.
- Hardware state reached by consumers includes NBIF scratch state, PCIe indirect index/data windows, BIOS/driver/firmware scratch registers, GFX MMIO remapping, RCC link/control/error state, BIF framebuffer access enablement, interrupt control, doorbell apertures, HDP coherency and flush state, BACO timers, GFX address LUTs, BIF ring pointers/watermarks, MSI-X table entries, GDC clock/power controls, PCIe capabilities, GPU IOV virtualization registers, and compute/memory partition capability/status registers.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can address a different NBIO segment if paired with a different base index.
- The generated naming convention is itself API surface because consumers often use token-pasted symbolic register names and the matching mask/shift macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes this header with `nbio_7_9_0_sh_mask.h` and uses visible chunk macros such as `regBIF_BX0_BIF_FB_EN`, `regRCC_DEV0_EPF0_RCC_CONFIG_MEMSIZE`, `regBIF_BX0_INTERRUPT_CNTL`, `regBIF_BX0_PCIE_INDEX2`, `regBIF_BX0_PCIE_DATA2`, `regBIF_BX0_PCIE_INDEX2_HI`, `regBIF_BX_PF0_GPU_HDP_FLUSH_REQ`, `regBIF_BX_PF0_GPU_HDP_FLUSH_DONE`, and partition-status/capability registers.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` includes this header and the matching mask header for NBIO 7.9 RAS interrupt integration, though the visible functions in that file mainly register interrupt source IDs rather than directly touching many offset macros.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`; this chunk only defines offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on generated NBIO base data in ASIC/IP offset headers and on AMDGPU SOC15 register helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, and field helpers such as `REG_GET_FIELD`/`REG_SET_FIELD`.
- Interrupt source IDs referenced by NBIO 7.9 users come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`, not from this offset header.
- Neighbor generated NBIO headers, especially other `nbio_7_*_offset.h` variants, are useful comparison points but are separate ASIC contracts; matching names do not guarantee matching offsets or base indexes.

## Risks And Invariants

- Numeric fidelity is the central invariant. This header is a generated hardware map; changing one offset or `_BASE_IDX` can silently redirect MMIO/config accesses.
- Offset and `_BASE_IDX` pairs must stay synchronized for `reg...` macros. A macro can compile with the wrong base selector and still target the wrong NBIO segment.
- The requested range has an expected dangling macro at the end: `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX3SCH_DW7` appears on line 2714, while its `_BASE_IDX` partner is outside this chunk.
- The include guard opens in this chunk but closes at the end of the full file, so lines 1-2714 are not a standalone complete header.
- Duplicate offsets are sometimes intentional. PCIe config-space field names often share DWORD offsets, and generated aliases may describe separate semantic views of the same location.
- The distinction between `cfg...` byte offsets and `reg...` base-indexed register entries matters. Treating config-space offsets as SOC15 register offsets, or assuming every `cfg...` macro needs `_BASE_IDX`, would be a false validation failure.
- Block prefixes encode hardware topology and access domain. Confusing `BIF_BX0`, `BIF_BX_PF0`, `RCC_DEV0_EPF0`, `RCC_DEV0_EPF0_0`, root-complex `RC0`, endpoint `EPF0`/`EPF1`, or later VF-specific names can compile but address the wrong function, PF/VF scope, or config-space window.
- Manual edits are high risk because later driver code relies on exact token names and the matching sh/mask header. Regeneration from the authoritative register database is safer than local hand adjustment unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_9_0_offset.h` after line 2714 contains the missing `_BASE_IDX` for the final visible `GPUIOV_GFX3SCH_DW7` macro, the rest of the GPU IOV GFX scheduling table, additional EPF/VF/root-complex blocks, and the closing `#endif`.
- Field-level semantics for visible registers require `nbio_7_9_0_sh_mask.h`, which is outside this chunk.
- Absolute register addresses cannot be resolved from this chunk alone because the NBIO base segment table and SOC15 helper macro definitions live elsewhere.
- Runtime behavior is implemented outside this generated header, primarily in NBIO 7.9 implementation and RAS integration files plus common AMDGPU register-access infrastructure.
- The generator source or hardware register database explaining gaps, aliasing, base-index choices, and block ordering is not present in this chunk.
