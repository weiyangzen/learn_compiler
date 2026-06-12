# Chunk Research: chunk_abc01421407f_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 7710-10477

## Scope

This chunk is a generated AMD NBIO 2.3 register-offset header segment. It contains only C preprocessor constants and address-block comments. There are no functions, structs, enums, local includes, runtime branches, or executable statements.

The range starts in the middle of the `nbio_nbif0_bif_bx_dev0_epf0_vf26_BIFPFVFDEC1` macro group, then covers the rest of the memory-mapped `mm...` virtual-function register groups for VF26 through VF30. It then switches to `cfg...` absolute config-space aliases for VF0 through VF30, followed by a large PCIe switch/upstream config block, PF indexed access aliases, SUM index/data aliases, and the beginning of the SWDS1 device config block. The chunk ends inside `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, so the SWDS1 block is incomplete in this range.

## APIs and Definitions

The public API surface is a set of generated macros consumed by AMDGPU register access code:

- `mm...` macros define NBIO register offsets relative to an address block.
- `mm..._BASE_IDX` macros define the base-aperture selector used with the corresponding `mm...` offset.
- `cfg...` macros define absolute config-space addresses and do not carry `*_BASE_IDX` companions in this visible section.
- Address-block comments document generated hardware decode groups and base addresses, but they are not C-visible symbols.

This chunk contains 2,188 `#define` lines: 1,970 register/address macros and 218 `*_BASE_IDX` macros.

Major visible `mm...` families:

- Tail of `mmBIF_BX_DEV0_EPF0_VF26_*` from `BIF_TRANS_PENDING` through mailbox and VMHV mailbox registers, with base index `2`.
- `mmRCC_DEV0_EPF0_VF26_GFXMSIX_*` MSI-X vector registers and PBA, with base index `3`.
- Full `mmBIF_BX_DEV0_EPF0_VF27` through `VF30` groups for `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2`.
- The repeated VF27-VF30 register shape includes indirect MM index/data selectors, RCC error/config/IOV identifiers, BIF bus-master and atomic error status, doorbell GPA aperture controls, HDP coherency flush controls, GPU HDP flush request/done registers, transaction-pending status, GFX address-LUT bypass, mailbox transmit/receive DW0-DW3, mailbox interrupt/control registers, VMHV mailbox, four GFX MSI-X vectors, and the MSI-X PBA.

Major visible `cfg...` families:

- `cfgBIF_BX_DEV0_EPF0_VF0` through `VF30` repeat the same VF register model as the `mm...` section but as absolute config addresses. The VF base addresses advance by `0x80000`, from `0xd0000000` for VF0 through `0xd0f00000` for VF30.
- `cfgRCC_DEV0_EPF0_VF0` through `VF30` provide absolute config addresses for each VF's RCC error/config identifiers and GFX MSI-X vector/PBA registers.
- `cfgPSWUSCFG0_1_*` maps a PCIe config space at base `0xfffe00000000`, including standard PCI header fields, bridge windows, capability pointers, PMI, PCIe capability and link/device control/status registers, MSI fields, vendor-specific capability, VC resources, serial number, AER status/masks/logs, secondary PCIe capability, lane equalization, ACS, multicast, LTR, ARI, L1 PM substate, ESM, DLF, 16 GT link/equalization state, margining controls, CCIX, and ESM lane equalization entries for 20 GT and 25 GT.
- `cfgBIF_BX_PF0_MM_INDEX`, `cfgBIF_BX_PF0_MM_DATA`, and `cfgBIF_BX_PF0_MM_INDEX_HI` expose PF indexed access aliases.
- `cfgSUM_INDEX` and `cfgSUM_DATA` expose SUM indexed access aliases at base `0x100000`.
- `cfgBIF_CFG_DEV0_SWDS1_*` begins a SWDS1 bridge/device config block at base `0xfffe10100000`; visible entries cover standard header fields through `DEVICE_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and select symbolic macro names at compile time. The effective access flow for `mm...` entries is:

1. Driver code or a register-list macro names a register such as `mmBIF_BX_DEV0_EPF0_VF27_GPU_HDP_FLUSH_REQ`.
2. Token-pasting or table construction also selects the companion `mm..._BASE_IDX`.
3. AMDGPU register access helpers combine the offset and base index with SoC base-address data to produce the final MMIO address.
4. The caller performs the actual read, write, poll, or update elsewhere.

For `cfg...` entries, this chunk already provides absolute config-space-style addresses. Driver code can use these constants as stable symbolic addresses for PCIe/NBIO config access paths. Bad constants here alter downstream control flow indirectly by causing later reads, writes, or polls to target the wrong hardware register.

## State and Data Effects

- The chunk itself has no mutable state and performs no I/O.
- The macros are compile-time data describing NBIO virtual-function, PCIe, doorbell, HDP flush, mailbox, MSI-X, and config-space register identity.
- The `mm..._BASE_IDX` values are part of address state. Visible base index `0` is used for VF `MM_INDEX`/`MM_DATA`/`MM_INDEX_HI`, base index `2` for BIFPFVFDEC1-style BIF/RCC registers, and base index `3` for GFX MSI-X/PBA registers.
- The `cfg...` VF addresses encode a visible stride pattern: VF0 starts at `0xd0000000`, each subsequent VF advances by `0x80000`, and per-register offsets are preserved within that VF aperture.
- Consumer state affected by these definitions includes SR-IOV virtual-function identification, doorbell aperture enablement and address windows, HDP coherency flush synchronization, transaction-drain checks, VM/hypervisor mailbox traffic, MSI-X vector programming, PCIe link/error/capability reporting, and bridge/device configuration.

## Dependencies

- This header depends on the generated AMD ASIC register naming contract. Consumers expect exact `mm`/`cfg` prefixes, VF instance tokens, and `_BASE_IDX` suffixes for token-pasting register-table macros.
- Field-level interpretation depends on the sibling NBIO 2.3 mask/shift header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`, and on hardware register documentation not present in this offset-only chunk.
- `mm...` absolute address resolution depends on generated NBIO base-address tables and AMDGPU MMIO/config accessor helpers outside this file.
- The VF mailbox, VMHV, doorbell, HDP flush, BIF transaction, and MSI-X definitions are meaningful only in the broader AMDGPU NBIO, PCIe, virtualization/SR-IOV, interrupt, and memory coherency paths.
- The `cfgPSWUSCFG0_1_*` block follows standard PCI/PCIe capability layouts, so users of these macros also depend on PCIe config-space semantics and any AMD-specific extension handling.

## Risks and Invariants

- Exact generated-register-map fidelity is the main invariant. A one-value drift can silently redirect hardware access while still compiling.
- `mm...` register macros and their `mm..._BASE_IDX` companions must stay paired. Missing or mismatched companions break token-pasting consumers or calculate addresses from the wrong aperture.
- The chunk starts mid-block at VF26, so local pair/block completeness checks must account for prior lines that contain the earlier VF26 BIFPFVFDEC1 definitions.
- The chunk ends mid-block in `cfgBIF_CFG_DEV0_SWDS1_*`, so local analysis cannot confirm the full SWDS1 capability list or the block terminator.
- Repeated VF blocks are deliberately regular. Mechanical deduplication or renaming would break the public macro API even when numeric offsets appear identical across VFs.
- Some config values intentionally share offsets or use byte/word-aligned PCI config addresses, for example adjacent PCI header fields and MSI fields. Duplicate or non-4-byte-aligned addresses are not automatically errors in config space.
- The VF stride pattern is critical for `cfg...` entries. A wrong base on one VF would make all otherwise-correct per-register offsets target the wrong virtual function.
- PCIe capability ordering and offsets in `cfgPSWUSCFG0_1_*` should be treated as an ASIC contract; reordering comments is harmless, but changing names or values can break capability discovery, error handling, lane equalization, margining, or CCIX-related paths.

## Unresolved Cross-Chunk References

- Prior chunk: the beginning of `mmBIF_BX_DEV0_EPF0_VF26_BIFPFVFDEC1`, including VF26 BME status, atomic error, doorbell aperture, and HDP flush definitions before line 7710.
- Next chunk: the remainder of `cfgBIF_CFG_DEV0_SWDS1_*` after `cfgBIF_CFG_DEV0_SWDS1_DEVICE_CNTL2`, plus any later NBIO 2.3 config blocks and the file closing guard.
- External mask/shift headers are required to identify bit fields, reset values, and safe read/modify/write behavior for the registers named here.
- Driver call sites that use these macros are outside the chunk, so the exact runtime paths for VF mailbox handling, HDP flush polling, doorbell setup, MSI-X setup, and PCIe capability management cannot be proven from this range alone.
- The generator input for this register map is not visible, so gaps, aliases, and block ordering must be reconciled against the generated source database or adjacent chunks during the final per-file merge.
