# Chunk Research: chunk_7f48cc715f16_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 17888-18521

## Scope

This chunk is the final slice of the generated NBIO 2.3 default-value header. It contains C preprocessor constants for reset/default values of PCIe/NBIO configuration registers and closes the `_nbio_2_3_DEFAULT_HEADER` include guard at line 18521.

The range is data-only. It defines 581 `#define` constants and contains no functions, structs, enums, inline helpers, runtime branches, or assignments. Most constants are `cfg..._DEFAULT` names for PCI configuration-space or NBIO config-space registers; the paired address constants and bitfield masks live in the companion `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h` headers.

## APIs And Data Defined

- The public surface is generated macro data named `cfg<REGISTER>_DEFAULT`, each expanding to a 32-bit or smaller hexadecimal default value.
- The chunk starts in the middle of the `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp` address block, covering only the tail of VF27 PCIe AER/TLP/ATS/ARI defaults.
- Complete VF config blocks are visible for `VF28`, `VF29`, and `VF30` under `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`.
- Each complete VF block has the same register shape: PCI identity/header defaults, BAR defaults, adapter ID, capability pointer, PCIe capability defaults, MSI/MSI-X defaults, vendor-specific extended capability defaults, AER status/mask/log defaults, ATS defaults, and ARI defaults.
- The repeated VF blocks use mostly zero defaults. Notable nonzero values include `ADAPTER_ID_DEFAULT 0x73101002`, `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_CAP_LIST_DEFAULT 0x0000c000`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT 0x11000000`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT 0x20020000`, and `PCIE_ATS_ENH_CAP_LIST_DEFAULT 0x2c000000`.
- Later address blocks define defaults for shadow PCI bridge registers, PF system MM index/data windows, system/SBIOS/BIOS scratch registers, interrupt controls, GFX MMIO register CAM remap registers, syshub index/data registers, RCC strap registers, endpoint/downstream PCIe controls, RCC GPUIOV and peer settings, BIF BX registers, PF mailbox and doorbell self-ring aperture defaults, GDC/A2S/NGDC settings, and four GFX MSI-X vector-table defaults plus PBA.

Visible address blocks in this chunk:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`
- `nbio_nbif0_rcc_shadow_reg_shadowdec`
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`
- `nbio_nbif0_bif_bx_SYSDEC`
- `nbio_nbif0_syshub_mmreg_syshubdec`
- `nbio_nbif0_rcc_strap_BIFDEC1`
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`
- `nbio_nbif0_rcc_dev0_BIFDEC1`
- `nbio_nbif0_bif_bx_BIFDEC1`
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`
- `nbio_nbif0_gdc_GDCDEC`
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`

## Control Flow

There is no direct control flow in this chunk. The preprocessor constants influence behavior only when included by C code that compares, initializes, restores, or documents NBIO register reset values.

The observed consumer path is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` includes this header along with `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. Runtime code uses `mm...`/`cfg...` register identifiers from the offset header and field definitions from the mask header with MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, `REG_SET_FIELD`, and `SOC15_REG_OFFSET`.
3. Default macros from this header provide generated reset-value constants for the same register namespace. The chunk itself does not show direct use sites for these specific macros, but name alignment with the offset and mask headers is required for any generated table, diagnostic, or reset-default consumer.

Because no executable code is present, there are no chunk-local loops, branches, locking rules, error paths, or call chains to analyze.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- The constants describe reset/default state for NBIO, BIF, RCC, GDC, PCIe endpoint/downstream, virtual-function config, doorbell, mailbox, scratch, interrupt, strap, and MSI-X related registers.
- VF28-VF30 defaults define an SR-IOV-style virtual function config-space image where most writable state starts cleared while capability-list pointers and advertised PCIe/MSI/AER/ATS metadata have fixed nonzero reset values.
- RCC strap defaults encode hardware identity and link/feature strap state. Examples include `cfgRCC_DEV0_EPF0_STRAP0_DEFAULT 0x30007310`, `cfgRCC_DEV0_EPF1_STRAP0_DEFAULT 0x3000ab38`, and several nonzero port strap defaults.
- Doorbell and aperture-related defaults are mostly disabled or zeroed, except `cfgBIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT 0x00000100`, which is the reset value consumers must account for before enabling self-ring doorbells.
- BIF address LUT defaults map entries 0-15 to their matching numeric values, forming a simple identity-like initial mapping.
- GDC/A2S/NGDC defaults include nonzero control values such as `cfgA2S_CNTL_CL0_DEFAULT 0x02a80540`, `cfgA2S_CPLBUF_ALLOC_CNTL_DEFAULT 0x11100001`, and `cfgNGDC_PG_MISC_CTRL_DEFAULT 0x14006000`.
- The visible MSI-X vector controls default to `0x00000001` for vectors 0-3, while vector addresses and message data default to zero and the PBA defaults to zero.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` directly includes this default header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies matching register-address macros for names in this chunk, for example `cfgBIF_CFG_DEV0_EPF0_VF30_1_*`, `cfgRCC_BIF_STRAP0`, `cfgBIF_BX_PF_DOORBELL_SELFRING_GPA_APER_*`, `cfgA2S_CNTL_CL0`, and `cfgRCC_DEV0_EPF0_GFXMSIX_*`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` supplies field masks and shifts for register fields used by NBIO code.
- Runtime access depends on AMDGPU SOC15 register helpers and `amdgpu_device` state in `nbio_v2_3.c`.
- PCIe, SR-IOV, doorbell, HDP flush, interrupt, and memory-controller access code in AMDGPU depends on the same NBIO register namespace, even when it uses offsets and masks rather than these default values directly.

## Risks And Invariants

- This is generated hardware contract data. Numeric default values should not be hand-edited unless the ASIC register database or generated source is intentionally changed.
- Macro names must remain synchronized with the offset and mask headers. Consumers may rely on token-pasting or generated table joins between `<register>`, `<register>_DEFAULT`, masks, and shifts.
- The chunk begins mid-address-block. A checker looking only at this range must not conclude that VF27 is incomplete in the full file; only the tail of VF27 is assigned to this chunk.
- The chunk ends at the file footer and includes the closing `#endif`. Removing or duplicating that line would break the include guard for the full header.
- Repeated VF28-VF30 blocks are intentionally near-identical. A deduplication or copy-paste cleanup could accidentally remove distinct VF-numbered macros that compile-time consumers need.
- Many defaults are zero because the hardware resets disabled, clear, or unprogrammed. Zero-value repetition is not evidence of dead data.
- Nonzero capability-list and strap defaults are especially sensitive: changing values like VF `CAP_PTR`, `MSI_MSG_CNTL`, `PCIE_ATS_ENH_CAP_LIST`, RCC straps, doorbell aperture control, or MSI-X vector control can alter how software interprets PCIe capabilities or initial NBIO state.
- Some adjacent `cfg...` and earlier-file `mm...` default namespaces represent overlapping register concepts through different access paths. Treat prefix differences as part of the generated API, not style noise.

## Unresolved Cross-Chunk References

- The start and full context of the `VF27` address block are in the preceding chunk; this chunk only sees its final PCIe error/log/ATS/ARI defaults.
- Earlier chunks define the include guard opening, license, and large portions of the same header's `mm..._DEFAULT` and `cfg..._DEFAULT` namespaces.
- Field-level semantics require `nbio_2_3_sh_mask.h`; default values alone do not identify which bits are reserved, enable bits, size fields, or status bits.
- Absolute register locations require `nbio_2_3_offset.h`; this chunk only supplies default values, not addresses.
- The generator or ASIC register database that produced the defaults is outside the repository slice, so the reason for specific reset values and block ordering cannot be verified from this chunk alone.
