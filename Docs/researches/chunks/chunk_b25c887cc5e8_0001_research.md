# Chunk Research: chunk_b25c887cc5e8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 1-2423

## Scope

This chunk begins the generated AMD NBIO 7.7.0 register-offset header. It contains the license, include guard, and the first 2,343 `#define` constants mapping symbolic register names to offsets within NBIO/PCIe configuration address blocks. The visible range is data-only: it has no C functions, structs, enums, inline helpers, or executable control flow.

The covered address blocks are:

- `nbio_iohub_nb_nbcfg_nb_cfgdec`: only `cfgNBCFG_SCRATCH_4`.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, `dev1_rc`, and a small `dev2_rc` subset: PCIe root-complex/bridge configuration-space offsets.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `epf6`: endpoint-function configuration-space offsets for function 0 through function 6.
- `nbio_pcie0_bifplr0_cfgdecp`, `bifplr1`, and the beginning of `bifplr2`: PCIe port/root-port configuration-space offsets.

The chunk stops inside the `cfgBIFPLR2` block after `cfgBIFPLR2_LANE_15_EQUALIZATION_CNTL_16GT`; the rest of `bifplr2` and later address blocks are outside this range.

## APIs And Constants

- The public surface is the include guard `_nbio_7_7_0_OFFSET_HEADER` plus preprocessor macros of the form `cfg... 0x...`.
- Root-complex blocks `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV1_RC_*` expose conventional PCI/PCIe capability offsets: vendor/device IDs, command/status, bridge bus windows, MSI, SSID/MSI map, PCIe capability, VC, AER, secondary PCIe, ACS, data-link feature, 16GT PHY, and margining registers.
- `cfgBIF_CFG_DEV2_RC_*` is much smaller in this visible range, limited mostly to bridge aperture, slot, IRQ bridge, and SSID capability registers.
- Endpoint-function blocks `cfgBIF_CFG_DEV0_EPF0_*` and `EPF1_*` provide a broad PCI endpoint configuration map: standard header/BARs, PMI, PCIe link/device capabilities, MSI/MSI-X, vendor-specific capabilities, AER logs, BAR capability controls, power budget/DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16GT PHY, lane margining, and VF resizable BAR registers.
- `EPF0` uniquely includes the GPUIOV vendor-specific capability window at offsets `0x0580` through `0x06f0`, including hypervisor/VM mailbox registers, context/FB layout, per-VF framebuffer registers for VF0 through VF30, and scheduler DW registers for UVD, VCE, GFX, and UVD1.
- `EPF2` and `EPF3` include USB/SATA-like capability offsets (`SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_*`, `SATA_IDP_*`) plus a reduced PCIe capability set. `EPF4` through `EPF6` follow a similar reduced endpoint pattern without the visible SATA IDP registers.
- `cfgBIFPLR0_*` and `cfgBIFPLR1_*` define root-port/port-layer PCIe configuration offsets, extending beyond common PCIe/AER/VC fields into multicast, L1 PM substates, DPC, RP PIO error logging, ESM, DLF, 16GT equalization, margining, CCIX/ESM 20GT and 25GT equalization, CCIX translation, and 32GT link registers.
- `cfgBIFPLR2_*` starts with the same pattern as `BIFPLR0/1` and is visible through the 16GT lane equalization block at the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are textual:

- Consumers include this header after selecting an NBIO 7.7.0 ASIC register namespace.
- Code that performs register access uses these symbolic offsets with separate register-access helpers/macros defined elsewhere in the AMDGPU driver.
- The addressBlock comments partition offsets into logical register spaces. Reused numeric offsets across blocks are intentional because each block has its own decode/base context.

## State

- No mutable state is declared or modified.
- The constants describe hardware-visible configuration state, not software storage. Examples include PCI command/status bits, BAR windows, MSI/MSI-X tables, link/device status, AER status/mask/severity registers, SR-IOV VF layout, GPUIOV mailbox/framebuffer allocation, and PCIe training/margining/equalization state.
- Several macro names intentionally alias the same offset because PCI capability layout depends on mode or width. Examples visible here include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, and endpoint MSI mask/data or pending/mask pairs sharing offsets such as `0x00ac` and `0x00b0`.

## Dependencies

- This header depends only on the C preprocessor and the surrounding AMDGPU register include conventions. It includes no other headers in the visible range.
- Semantic interpretation of each offset depends on companion headers for bitfield masks/shifts, likely corresponding `*_sh_mask.h` files for NBIO 7.7.0, and on AMDGPU register access layers that know the selected instance, address block, and bus/function context.
- The register names mirror PCI/PCIe architectural capability names, so consumers also depend on PCIe configuration-space rules for register width, capability chaining, write-one-to-clear status fields, and negotiated link features.
- The repeated addressBlock names indicate generated content from an ASIC register database; preserving exact spelling is important because other generated headers and driver code may refer to these macro names directly.

## Risks And Invariants

- Offsets are address-block relative. Treating a `cfgBIF_CFG_DEV0_EPF*` offset as interchangeable with a `cfgBIFPLR*` or root-complex offset can target the wrong decode path even when the numeric offset is identical.
- Register access width is not encoded in the macro value. Many offsets are byte- or halfword-aligned (`0x0009`, `0x003d`, `0x0431`, etc.); callers must use the correct 8/16/32-bit access semantics expected by the hardware and surrounding accessors.
- Duplicate offsets inside one block are intentional aliases for alternate layouts, especially around MSI and MSI-64 capability fields. Automated duplicate-detection or de-duplication would be unsafe without PCI capability context.
- The file is generated and highly repetitive. Manual edits risk diverging from ASIC documentation, breaking macro names consumed elsewhere, or creating subtle offset mismatches across repeated EPF/BIFPLR blocks.
- The include guard starts in this chunk but closes much later in the file, outside the requested range. Any analysis limited to this chunk should not assume the full header terminates here.
- The chunk boundary splits `cfgBIFPLR2_*`; a per-file summary must merge the continuation before drawing conclusions about the full BIFPLR2 register map.

## Unresolved Cross-Chunk References

- The rest of `nbio_pcie0_bifplr2_cfgdecp` begins immediately after line 2423 and likely completes the margining/CCIX/32GT pattern shown for `BIFPLR0` and `BIFPLR1`.
- Later `BIFPLR3`, `BIFPLR4`, `pcie1`, RCC, BIF miscellaneous/reset/RAS, IOHUB, IOMMU, and duplicated block variants are not visible here.
- Bitfield mask/shift definitions, register access macros, and call sites that read/write these offsets are outside this chunk.
- The source generator or ASIC register database that produced the header is not visible, so this chunk cannot validate whether the offsets match hardware documentation.
