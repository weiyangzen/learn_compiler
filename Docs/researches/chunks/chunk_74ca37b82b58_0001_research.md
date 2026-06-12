# Chunk Research: chunk_74ca37b82b58_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`
Line range: 1-2479

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.11.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_7_11_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for NBIO, PCIe/BIF, IOMMU L2, RAS, and PCI configuration-space register offsets plus companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover early NB config scratch/register aliases, NB misc and RAS blocks, PSP RAS status, internal sideband/RC bridge indirect registers, IOMMU L2A controls, IOAPIC feature enable, PCIe USB4 controls, Dev0 root-complex configuration space, Dev0 endpoint function 0 and 1 configuration spaces, and the beginning of Dev0 endpoint function 2. The chunk ends inside the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block after `regBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL_BASE_IDX`; the EPF2 block continues in the next chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named mostly with the `reg` prefix, for example `regNB_CNTL`, `regTRAP_STATUS`, `regL2_CONTROL_0`, `regBIF_CFG_DEV0_RC0_VENDOR_ID`, and `regBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL`.
- `reg<REGISTER>` constants hold generated register offsets. Many NBIO/NB config registers use large generated offsets such as `0xe84000`, while PCI configuration-space blocks use smaller function-relative offsets such as `0x0000`, `0x10000`, `0x10400`, and `0x10800`.
- `reg<REGISTER>_BASE_IDX` constants select the generated SOC15 base segment. In this chunk all visible `*_BASE_IDX` values are `5`, matching the NBIO base-index convention used by SOC15 register helpers.
- Lines 1-2479 contain 2,379 `#define` directives: 1 include-guard macro, 1,192 non-`BASE_IDX` offset-style macros, and 1,186 visible `*_BASE_IDX` macros. The six visible non-guard macros without local base-index partners are the initial bare configuration offsets `cfgNBCFG_SCRATCH_0` through `cfgNBCFG_SCRATCH_4` and `cfgPCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`.
- Several macro names intentionally share the same offset because different symbolic fields or PCI config views occupy the same dword. Examples include vendor/device ID pairs, command/status pairs, capability header/control pairs, MSI data aliases, lane equalization pairs, DPA substate allocations, and SR-IOV packed fields.

Major visible register families include:

- NB/NBCFG and misc: vendor/device/command/status IDs, NB scratch registers, PCI arbitration, DRAM/MMIO range registers, interrupt control registers, CAM target registers, VDM controls, stall controls, PSP/SMU/FASTREG/MISC base-address registers, SMU block/status, and trap request/response registers.
- Trap windows: `TRAP0` through `TRAP15` control, address, command, and mask register groups, plus common trap request/response data arrays.
- System bridge and MCA interrupt controls: `regSB_*`, USB QoS, and `regMCA_SMN_INT_*` registers.
- RAS and poison handling: NB parity severity/control, sync flood/NMI/internal poison status and masks, egress poison status/masks/severity, APML status/control/trigger, and PSP poison status registers.
- Indirect and bridge access: internal sideband steering/latency and three `PCIE0RCBDG_INDCFG*` index/data register pairs.
- IOMMU L2A: performance counters, L2 status/control, DTC/ITC/PTC cache controls, credit/update-filter controls, error-rule controls, page-size control, memory power-gating controls, and ECO control.
- PCIe/USB4 direction controls: USB4 TX/RX/AL controls, hysteresis, error, link-control, CPM, PCIe power, and master-control registers.
- Dev0 root-complex PCI config space: standard PCI header, bridge windows, PM/PCIe/MSI/SSID/vendor-specific/VC/device-serial/AER/secondary/ACS/DLF/16GT/margining/RTR capability registers.
- Dev0 endpoint function 0 and 1 PCI config spaces: standard endpoint headers, BARs, ROM/cap pointers, MSI/MSI-X, vendor-specific capabilities, AER, BAR resize, power budget, DPA, secondary, lane equalization, ACS/ATS/page request/PASID/multicast/LTR/ARI/SR-IOV, 16GT, margining, VF resize BAR, RTR, and GPUIOV capability registers where present.
- Dev0 endpoint function 2 start: standard endpoint header, USB/SATA-adjacent capability aliases such as `SBRN`, `FLADJ`, `DBESL_DBESLD`, MSI/MSI-X, SATA capability/index/data registers, vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI capability registers.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C code through macro expansion.

The typical consuming flow is:

1. NBIO 7.11 or DCN 3.5/3.5.1 code includes `nbio_7_11_0_offset.h` and, when field access is needed, `nbio_7_11_0_sh_mask.h`.
2. Register helper macros paste a symbolic register name into `reg<name>` and often `reg<name>_BASE_IDX`.
3. SOC15 helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` combine the generated offset/base-index data with the device's NBIO instance base.
4. Field helpers such as `REG_SET_FIELD` use the matching mask/shift header to construct values written to the computed MMIO address.

This chunk affects control flow indirectly. A wrong offset or base index can route later NBIO initialization, PCIe capability setup, doorbell/remap programming, IOMMU/cache tuning, RAS handling, interrupt routing, or display-resource setup to the wrong hardware register while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive hardware MMIO and PCI configuration-space addresses.
- Hardware state reached through consumers includes NBIO scratch/configuration registers, MMIO/DRAM aperture registers, trap request/response state, SMU/PSP/FASTREG base-address windows, stall/VDM/CAM controls, RAS poison/severity state, IOMMU L2 caches and counters, USB4/PCIe link controls, PCI bridge windows, MSI/MSI-X state, AER status/masks/logs, ACS/ATS/PASID/SR-IOV capability state, BAR resize controls, DPA power-allocation state, and lane margining/equalization status.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can target a different address space if paired with the wrong SOC15 base segment.
- The generated naming convention is part of the API. Token-pasting users depend on exact prefixes, instance/function identifiers, and suffixes rather than on manually declared C symbols.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header with `nbio_7_11_0_sh_mask.h` and uses NBIO 7.11 register constants for remap registers, revision IDs, memory size, doorbell ranges, HDP/PCIE port access, and aperture controls.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header alongside DCN 3.5 and MMHUB offset/mask headers for display resource setup on ASICs that use this NBIO block.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header alongside DCN 3.5.1 and MMHUB offset/mask headers.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`; this chunk only supplies offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on AMDGPU SOC15 register helpers and generated IP base data used by macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- Neighbor NBIO generated headers such as `nbio_7_7_0_offset.h` and `nbio_7_2_0_offset.h` contain similar register names and are useful comparison points, but this file is the NBIO 7.11.0-specific register contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO or PCI config-space accesses while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for the generated `reg` API. In this range, the first six bare `cfg*` macros are expected exceptions without visible `*_BASE_IDX` partners.
- Duplicate offset values are not automatically bugs. Many PCI config registers intentionally expose multiple symbolic names for fields packed into the same dword.
- Instance, device, function, and capability prefixes encode hardware topology. Confusing `RC0`, `EPF0`, `EPF1`, `EPF2`, lane numbers, VM/VF registers, or capability families can compile but target the wrong PCI function or capability register.
- The repeated PCIe capability sequences are highly regular but not identical. For example EPF2 includes SATA-related capability/index/data registers and does not expose all of the same extended capabilities visible in EPF0 and EPF1 within this range.
- The include guard opens in this chunk and closes much later in the full 9,406-line file, so lines 1-2479 are not a standalone complete header.
- This is generated hardware-description data. Manual edits are high risk unless they are backed by the authoritative ASIC register database or a clearly documented hardware erratum.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_11_0_offset.h` after line 2479 contains the rest of the Dev0 EPF2 block, later Dev0 endpoint functions, Dev1/Dev2 root-complex and endpoint function blocks, RCC/BIF/GDC/RAS blocks, alternate base-address views, and the closing `#endif`.
- The EPF2 block continues immediately after this range with `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`, followed by the Dev0 EPF3 block.
- Field-level semantics for all visible registers require `nbio_7_11_0_sh_mask.h`, which is outside this chunk.
- Runtime behavior is implemented outside this generated header in NBIO, AMDGPU, SOC15 register-helper, PCIe, doorbell, RAS, and DCN resource code. This chunk only supplies register-address inputs to those paths.
- The generator source or hardware register database that explains gaps, aliases, omitted base-index partners for `cfg*` macros, and block ordering is not visible in this chunk.
