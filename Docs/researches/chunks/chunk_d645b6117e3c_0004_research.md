# Chunk Research: chunk_d645b6117e3c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 8704-11803

## Scope

This chunk is a generated-register-default slice of the AMD NBIO 2.3 default header. It contains only preprocessor constants: 2,755 `#define` lines and generated `// addressBlock:` comments. There are no functions, structs, enums, runtime branches, storage objects, or include directives in the requested range.

The visible constants describe default reset/configuration values for SR-IOV virtual-function register spaces under `DEV0_EPF0`. The first half covers PCI configuration-space defaults for VFs 10-30, and the second half covers MMIO/RCC/BIF default registers for VFs 0-23. The chunk starts mid-way through the VF10 PCI config block and ends mid-way through the VF23 BIFPFVFDEC1 block.

## APIs And Data Defined

The exported API surface is macro constants ending in `_DEFAULT`. Consumers can include this header and refer to compile-time reset defaults by symbolic register name.

Macro families visible in this range:

- `cfgBIF_CFG_DEV0_EPF0_VF<n>_0_*_DEFAULT`: PCI configuration-space defaults for virtual functions. The range includes the tail of VF10, complete VF11-VF30 config blocks, and no PF config block.
- `mmBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT`: NBIO BIF_BX MMIO/BIF defaults for per-VF register apertures.
- `mmRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: RCC defaults for per-VF configuration, doorbell aperture, function identity, and GFX MSI-X state.

The count by macro prefix is:

- `cfgBIF_CFG_DEV0_EPF0_VF*`: 1,656 definitions.
- `mmBIF_BX_DEV0_EPF0_VF*`: 588 definitions.
- `mmRCC_DEV0_EPF0_VF*`: 511 definitions.

The PCI config blocks follow a repeated generated layout. For each complete VF11-VF30 block, the header defines defaults for vendor/device IDs, command/status, revision and class-code bytes, cache/latency/header/BIST, six BARs, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, PCIe capability registers, MSI/MSI-X capability registers, PCIe vendor-specific and AER enhanced capability registers, header/TLP logs, ATS capability/control, and ARI capability/control.

The nonzero PCI config defaults are repeated once per complete visible VF config block:

- `ADAPTER_ID_DEFAULT` is `0x73101002`.
- `CAP_PTR_DEFAULT` is `0x00000048`.
- `PCIE_CAP_LIST_DEFAULT` is `0x0000a000`.
- `PCIE_CAP_DEFAULT` is `0x00000002`.
- `LINK_CAP_DEFAULT` is `0x00000d04`.
- `DEVICE_CAP2_DEFAULT` is `0x00010000`.
- `LINK_CAP2_DEFAULT` is `0x0000001e`.
- `MSI_CAP_LIST_DEFAULT` is `0x0000c000`.
- `MSI_MSG_CNTL_DEFAULT` is `0x00000082`.
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT` is `0x11000000`.
- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT` is `0x20020000`.
- `PCIE_ATS_ENH_CAP_LIST_DEFAULT` is `0x2c000000`.

The per-VF MMIO/RCC groups repeat for VF0-VF22 completely within this chunk and begin VF23:

- `SYSPFVFDEC`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` defaults, all zero.
- `RCC ... BIFPFVFDEC1`: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`, all zero.
- `BIF_BX ... BIFPFVFDEC1`: BME status, atomic error log, self-ring doorbell GPA aperture base high/low/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction-pending status, address LUT bypass, mailbox transmit/receive DWORDs, mailbox control/interrupt control, and VM/HV mailbox defaults. In complete visible groups, only `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is nonzero, at `0x00000100`.
- `RCC ... BIFDEC2`: GFX MSI-X vector address/data/control defaults for vectors 0-3 plus `GFXMSIX_PBA`. The address/data/PBA defaults are zero, and every visible `GFXMSIX_VECT*_CONTROL_DEFAULT` is `0x00000001`, meaning the default control word has bit 0 set according to the matching field masks.

## Control Flow

There is no runtime control flow. There are also no preprocessor conditionals inside the requested line range. The only ordering is generated register-map order:

1. Finish `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`.
2. Define complete PCI config defaults for `vf11_bifcfgdecp` through `vf30_bifcfgdecp`.
3. Define complete per-VF SYSPFVFDEC/RCC/BIF_BX/BIFDEC2 default groups for VF0-VF22.
4. Start the VF23 SYSPFVFDEC, RCC BIFPFVFDEC1, and BIF_BX BIFPFVFDEC1 groups, stopping at `BIF_TRANS_PENDING_DEFAULT`.

Runtime behavior is entirely in consumers that include this header, select a register macro, combine it with offsets and masks from companion headers, and perform register accesses through AMDGPU SOC15 helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, call functions, or mutate driver data.

The constants indirectly describe expected hardware reset/default state. If a consumer uses these macros for reset verification, emulation, initialization comparisons, or generated register tables, incorrect values would affect interpretation of:

- SR-IOV virtual PCI config-space identity and capability layout for VFs 10-30.
- PCIe capability, MSI/MSI-X, AER, vendor-specific, ATS, and ARI defaults exposed to VFs.
- Per-VF doorbell aperture configuration and self-ring doorbell controls.
- RCC memory-size/configuration and IOV function identity defaults.
- HDP coherency flush control/status and BIF transaction-pending status.
- VF mailbox transmit/receive/control defaults used by virtualization paths.
- GFX MSI-X vector address/data/control/PBA default state.

The dominant default value is zero. The notable nonzero values encode capability-list pointers and capability headers in config space, masked MSI-X vector defaults, and self-ring doorbell aperture control defaults.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` directly includes `nbio/nbio_2_3_default.h`, plus the matching `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the register address/offset macros corresponding to these default-value names.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` supplies field shift/mask definitions for interpreting or writing the corresponding register bits.
- AMDGPU SOC15 register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `WREG32_FIELD15`, and `REG_SET_FIELD` are the likely access path for related NBIO registers in runtime code.
- `nbio_v2_3.c` uses related non-VF NBIO registers for memory size, doorbell aperture enablement, self-ring doorbell configuration, HDP remapping, and interrupt setup. This chunk supplies per-VF defaults for the same broad NBIO/RCC/BIF concepts rather than executable policy.
- The generated register database or ASIC documentation is an external source of truth. This file alone does not prove that any default value matches silicon behavior.

## Risks And Invariants

- Boundary risk: line 8704 starts after the first three VF10 config macros. `cfgBIF_CFG_DEV0_EPF0_VF10_0_VENDOR_ID_DEFAULT`, `DEVICE_ID_DEFAULT`, and `COMMAND_DEFAULT` are immediately before the range, so VF10 is not self-contained in this chunk.
- Boundary risk: line 11803 ends inside `nbio_nbif0_bif_bx_dev0_epf0_vf23_BIFPFVFDEC1`. The rest of VF23 BIF_BX mailbox/address-LUT defaults and the VF23 RCC `BIFDEC2` MSI-X defaults are after this chunk.
- The PCI config blocks are highly repetitive. A one-character VF-number error, capability-name error, or default-value drift can silently associate a valid-looking constant with the wrong virtual function or wrong PCI capability.
- Nonzero capability-list defaults define a chain-like PCI capability topology. Incorrect pointer/header defaults can cause VF PCI config-space enumeration or capability parsing to differ from hardware expectations.
- `ADAPTER_ID_DEFAULT` embeds `0x1002` in the low halfword and appears on every visible VF config block. Any generator or parser should preserve endian interpretation and avoid treating it as an arbitrary decimal constant.
- `GFXMSIX_VECT*_CONTROL_DEFAULT` defaults to `0x00000001` for visible vectors, while address/data defaults are zero. Consumers must use the matching shift/mask header to know whether bit 0 is a mask bit, enable bit, or other control bit.
- `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is consistently `0x00000100` for visible per-VF BIF_BX groups. This nonzero default is easy to miss because surrounding doorbell base and flush defaults are zero.
- The macro namespace is global after inclusion. Including incompatible ASIC-family NBIO headers in the same translation unit can create redefinition hazards or cause code to use defaults from the wrong ASIC generation.
- Default headers must remain synchronized with offset and shift/mask headers. A correct default value paired with the wrong offset or field mask is still a hardware-programming bug.

## Unresolved Cross-Chunk References

- The file-level license, include guard, and earlier NBIO default blocks are outside this range.
- The beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp` is before line 8704.
- PCI config defaults for VF0-VF9 and the earlier part of VF10 are outside this chunk.
- The remainder of VF23 BIF_BX `BIFPFVFDEC1`, including `NBIF_GFX_ADDR_LUT_BYPASS`, mailbox transmit/receive DWORDs, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`, is after line 11803.
- VF23 RCC `BIFDEC2` MSI-X defaults and later VF per-function blocks continue after this chunk.
- Bit-level semantics for every visible default require `nbio_2_3_sh_mask.h`; this chunk does not define field widths, reserved bits, read-only bits, write-one-to-clear behavior, or polling semantics.
- Actual use of these defaults in reset, virtualization, FLR, doorbell, mailbox, or MSI-X flows must be resolved in AMDGPU NBIO and SR-IOV consumer code, not in this macro-only slice.
