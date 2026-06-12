# Chunk Research: chunk_f5c1edaf9e8a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 1-2410

## Scope

This chunk is the opening slice of the generated NBIO 7.2.0 register-offset header. It starts with the AMD MIT-style license, opens the `_nbio_7_2_0_OFFSET_HEADER` include guard, and defines PCI/PCIe configuration-space offset macros for NBIF root-complex, endpoint-function, and BIFPLR port register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. All visible address blocks declare `base address: 0x0`; the macro values are offsets within the relevant PCI/PCIe configuration block rather than full MMIO addresses.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named mostly as `cfgBIF_CFG_*` and `cfgBIFPLR*_*`.
- This chunk contains 2,345 visible `#define` lines: the include guard plus 2,344 register-offset constants.
- Unlike many SOC15 MMIO offset headers, the visible macros in this range do not have paired `*_BASE_IDX` constants. Consumers treat these as configuration-space offsets or feed them through NBIO/PCIe access helpers that supply the addressing context externally.
- Visible address blocks and coverage:
  - `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, lines 25-211: 185 `cfgBIF_CFG_DEV0_RC_*` root-complex offsets, from vendor/device/command/status through PCIe 16GT and margining lane status.
  - `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, lines 214-400: 185 `cfgBIF_CFG_DEV1_RC_*` root-complex offsets with the same shape as device 0.
  - `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, lines 403-755: 351 `cfgBIF_CFG_DEV0_EPF0_*` endpoint-function offsets, including BARs, MSI/MSI-X, PCIe capabilities, AER, SR-IOV/ARI/ATS/PASID/PRI/TPH, power-budgeting, atomic operation, reset-related ACS, and large GPU IOV vendor-specific regions.
  - `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, lines 758-1110: 351 `cfgBIF_CFG_DEV0_EPF1_*` endpoint-function offsets mirroring EPF0.
  - `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` through `EPF6`, lines 1113-2075: five 189-macro endpoint-function blocks. These share the standard PCI/PCIe capability set through TPH steering table entries but omit the larger GPU IOV tail present in EPF0/EPF1.
  - `nbio_pcie0_bifplr0_cfgdecp`, lines 2078-2351: 272 `cfgBIFPLR0_*` offsets for PCIe root-port/link-layer configuration, including bridge config registers, PCIe capabilities, AER, secondary PCIe capability, ACS, DLF, 16GT PHY controls, margining, CCIX, and ESM equalization controls.
  - `nbio_pcie0_bifplr1_cfgdecp`, lines 2354-2410: the first 55 `cfgBIFPLR1_*` offsets, from basic bridge config through `cfgBIFPLR1_MSI_CAP_LIST`. The rest of BIFPLR1 is outside this chunk.

Major visible register families include:

- Conventional PCI configuration header fields: vendor/device IDs, command/status, class/revision, cache/latency/header/BIST, BARs, ROM base, capability pointer, interrupt pin/line, bridge windows, and bridge control.
- Power management, MSI, MSI-X, SSID, and MSI-map capability offsets.
- PCIe capability and extended capability offsets: device/link/slot/root capability and control/status registers, VC resources, device serial number, AER status/mask/severity/logging, secondary PCIe capability, ACS, DLF, 16GT PHY, and lane margining controls.
- Endpoint-only extended features: SR-IOV, ARI, ATS, PASID, PRI, TPH requester controls and steering tables, power budgeting, atomic operations, reset controls, and GPU IOV vendor-specific scheduling/state areas.
- BIFPLR root-port features: root-port PIO error logging, ESM capability/control/status, CCIX capability/control/status, and lane equalization controls for 20GT and 25GT modes.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by other driver code to calculate register or configuration-space offsets.

The typical consuming flow is:

1. A C source file includes `nbio/nbio_7_2_0_offset.h` and often the matching `nbio/nbio_7_2_0_sh_mask.h`.
2. Code names a register offset macro directly, or token-pasting register helper macros expand a symbolic register name into one of these constants.
3. NBIO, SOC15, or PCIe-port access helpers combine the offset with the active hardware instance, base table, aperture, or configuration-space access path.
4. The resulting register access programs NBIO, PCIe root-port, endpoint-function, interrupt, doorbell, memory aperture, or link capability state.

Because this header is data-only, it influences control flow indirectly. An incorrect offset can cause later read/modify/write paths to inspect or program the wrong hardware register, which can change NBIO initialization, PCIe enumeration behavior, doorbell setup, SR-IOV configuration, AER/error handling, or link training support.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define the address map used by consumers to access NBIO and PCIe configuration state.
- State affected by consumers includes PCI command/status bits, BARs and bridge windows, interrupt routing, power-management state, MSI/MSI-X message configuration, PCIe link/device/root controls, AER status and logs, ACS policy, SR-IOV/ARI/ATS/PASID/PRI/TPH controls, GPU IOV scheduling registers, lane equalization/margining data, CCIX/ESM status, and root-port PIO exception logs.
- Duplicate numeric offsets are sometimes intentional aliases based on PCI capability layout. Examples visible in this chunk include MSI address/data overlays such as `*_MSI_MSG_ADDR_HI` and `*_MSI_MSG_DATA` both using `0x00a8`, plus endpoint MSI mask/pending aliases at `0x00ac` and `0x00b0`.
- The root-complex, endpoint-function, and BIFPLR blocks reuse many offset values under different macro prefixes. The prefix selects the logical device/function/port block; the numeric offset alone is not enough to identify the target.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header with `nbio_7_2_0_sh_mask.h` and uses NBIO register definitions for revision ID, memory access, doorbell aperture/ranges, interrupt control, HDP remapping, and related NBIO setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this header as part of DCN 3.0.1 resource setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header as part of DCN 3.1 resource setup.
- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; it supplies `__SHIFT` and `_MASK` constants for fields in the registers whose offsets are defined here.
- Register access depends on AMDGPU/SOC15 helper macros and NBIO-specific accessors such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `REG_SET_FIELD`.
- Neighbor generated NBIO headers such as `nbio_7_0_offset.h`, `nbio_7_4_offset.h`, `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h` define related ASIC register maps. Similar names across versions must not be assumed interchangeable.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. Numeric offsets, prefixes, and suffix spelling are part of the driver API.
- This file is generated-style hardware description data; manual edits are high risk because wrong values can compile cleanly while targeting the wrong PCI configuration register.
- Macro names are consumed directly and may also be formed by token-pasting helpers. Renaming or normalizing prefixes such as `cfgBIF_CFG_DEV0_EPF0_*` or `cfgBIFPLR0_*` can break compilation.
- Repeated offsets across blocks are expected. A duplicate-offset scanner must scope checks by address block and must account for legal overlays inside MSI/MSI-X and PCI capability layouts.
- EPF0 and EPF1 have a longer GPU IOV vendor-specific tail than EPF2-EPF6 in this chunk. Treating all endpoint-function blocks as structurally identical would lose real ASIC differences.
- The chunk opens the include guard but does not close it. The full header continues well past line 2410, so this requested range is not a standalone compilable header slice.
- The range ends in the middle of `nbio_pcie0_bifplr1_cfgdecp`; chunk-local completeness checks will falsely report a truncated BIFPLR1 block unless they account for the next chunk.
- All visible address block comments list base address `0x0`, but that does not mean all registers share one global physical base. Consumers provide the block context through configuration-space or SOC15/NBIO access paths.

## Unresolved Cross-Chunk References

- Lines after 2410 contain the remainder of `cfgBIFPLR1_*`, later `cfgBIFPLR2` through `cfgBIFPLR6` blocks, additional NBIF/RCC/GDC/SYSHUB/misc/RAS/SION/register-block sections, higher-base remapped address blocks, and the closing `#endif`.
- The chunk stops at `cfgBIFPLR1_MSI_CAP_LIST`; the corresponding MSI control/address/data, SSID, MSI-map, PCIe extended capabilities, AER, secondary PCIe, ACS, DLF, margining, CCIX, and ESM definitions for BIFPLR1 are outside this range.
- Field-level semantics require `nbio_7_2_0_sh_mask.h`; this offset chunk cannot determine bit meanings, read/write permissions, reset values, or side effects by itself.
- Absolute address formation depends on AMDGPU SOC15/NBIO base tables and access macros outside this header.
- The generator input or hardware register database for NBIO 7.2.0 is not present in the chunk, so the authoritative reason for gaps, aliases, and per-function block differences remains external.
