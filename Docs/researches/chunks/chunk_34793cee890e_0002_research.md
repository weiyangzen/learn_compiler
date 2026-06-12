# Chunk Research: chunk_34793cee890e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`  
Line range: 2494-4955

## Scope

This chunk is a middle slice of the generated NBIF 6.3.1 register-offset header. It contains only preprocessor `#define` constants plus generated `// addressBlock:` and `// base address:` comments. There are no functions, structs, enums, inline helpers, runtime branches, or local includes in this range.

The slice starts inside the `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block, at the tail of VF0 MSI/MSI-X and PCIe extended capability offsets. It then covers full virtual-function config-space blocks for `DEV0_EPF0_VF1` through `DEV0_EPF0_VF7`, full endpoint-function config-space blocks for `DEV0_EPF1` through `DEV0_EPF3`, several RCC decode/control blocks, two RCC PFC blocks, and the beginning of the USB MSI-X table block. The chunk ends mid-table at `regPCIEMSIX_VECT33_ADDR_LO`.

## APIs And Exports

- `regBIF_CFG_DEV0_EPF0_VF0_*` macros in this chunk cover the tail of VF0: MSI pending 64-bit state, MSI-X capability/table/PBA offsets, vendor-specific PCIe extended capability offsets, AER status/mask/severity/header-log/TLP-prefix-log offsets, and ARI capability/control offsets.
- `regBIF_CFG_DEV0_EPF0_VF1_*` through `regBIF_CFG_DEV0_EPF0_VF7_*` define complete PCI configuration register-offset APIs for seven SR-IOV virtual functions. Each VF block uses base index `5` and a 0x400 stride in the macro values: VF1 starts at `0x18400`, VF2 at `0x18800`, through VF7 at `0x19c00`.
- The VF blocks expose standard PCI config header offsets: vendor/device ID, command/status, revision/class, cache-line/latency/header/BIST, BAR1-BAR6, CardBus CIS, adapter ID, ROM base, capability pointer, interrupt/min-grant/max-latency, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific PCIe, AER, TLP prefix logging, and ARI.
- `regBIF_CFG_DEV0_EPF1_*`, `regBIF_CFG_DEV0_EPF2_*`, and `regBIF_CFG_DEV0_EPF3_*` define endpoint-function config-space offsets. EPF1 starts at `0x10400`, EPF2 at `0x10800`, and EPF3 at `0x10c00`, all with base index `5`.
- EPF1 includes the standard header, vendor/PMI/PCIe capabilities, MSI/MSI-X, vendor-specific capability, device serial number, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI offsets.
- EPF2 and EPF3 include a similar endpoint-function surface, with USB-style `SBRN`, `FLADJ`, and `DBESL_DBESLD` offsets at the same register word before PCIe capability entries. They also include BAR, power-budget, DPA, ACS, PASID, and ARI enhanced capabilities.
- `regRCC_DEV0_1_*` defines RCC root/device control offsets for VDM support, bus control, feature-control misc, link controls, requester-ID restore, LTR local-switch control, MH arbitration, and margin parameter control.
- `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*` expose endpoint and downstream PCIe/RCC control offsets, including scratch/control/status, interrupt control/status, RX/TX controls, config and bus controls, strap registers, DPA capability/control/substate power allocation, PME control, requester ID, error control, link-speed control, and LTR message information.
- `regRCC_PFC_AMDGFX_*` and `regRCC_PFC_AMDGFXAZ_*` define PFC offsets for LTR control, PME restore, sticky restore slots 0-5, and auxiliary power control for two PFC decode blocks.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT33_ADDR_LO` define the beginning of an MSI-X table for `nbif_pciemsix_0_usb_MSIXTDEC`, with each vector normally containing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` offsets. Complete vectors 0-32 are present; vector 33 begins in this chunk and continues in the next chunk.

These macros are the public compile-time API of the chunk. Consumers include this header and pass the `reg*` offset plus matching `_BASE_IDX` to AMDGPU register-access helpers or generated tables. The macros do not create linkable symbols.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order:

1. Continue the VF0 PCIe capability tail from a previous chunk.
2. Emit complete VF1-VF7 config-space offset groups, each introduced by an address-block/base-address comment.
3. Emit complete EPF1-EPF3 endpoint-function config-space offset groups.
4. Emit RCC control/decode groups under a shared `0x10131000` base-address region.
5. Emit two PFC groups at `0x10134000` and `0x10134200`.
6. Begin the USB MSI-X table group at `0x10178000`, ending mid-vector.

Macro ordering is still important for review and generator consistency. Downstream C code normally references these constants by name, but generated-header diffs and chunk merging rely on the address-block ordering staying intact.

## State And Data Model

The represented state is NBIF/PCIe register address metadata, not live software state. Each register-like export usually appears as a pair:

- `reg...` expands to a register offset literal such as `0x18400`, `0xc440`, or `0x1e000`.
- `reg..._BASE_IDX` expands to `5` throughout this chunk, identifying the register aperture/base index expected by AMDGPU access helpers.

Several macro names intentionally alias the same 32-bit register word because they describe different fields or logical PCI config registers inside that word. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID` sharing `...400`, `COMMAND` and `STATUS` sharing `...401`, multiple class-code fields sharing `...402`, MSI address/data/mask variants sharing words, `DEVICE_CNTL` and `DEVICE_STATUS` sharing the same word, and `ARI_CAP`/`ARI_CNTL` sharing the same word.

The config-space layout is highly regular:

- VF1-VF7 are sparse SR-IOV VF config blocks with no vendor/PMI/BAR/power-budget/PASID capability blocks beyond the VF-specific set visible here; each VF address range advances by `0x400`.
- EPF1-EPF3 are physical endpoint-function config blocks with fuller capability sets. EPF1 has device serial number entries at `0x10450`-`0x10452`; EPF2/EPF3 instead show USB-related `SBRN`, `FLADJ`, and `DBESL_DBESLD` entries at `0x10818`/`0x10c18`.
- RCC and PFC offsets use compact contiguous register ranges: RCC root starts at `0xc440`, RCC endpoint at `0xc44c`, downstream at `0xc468`, downstream-port controls at `0xc475`, PFC AMDGFX at `0xd040`, and PFC AMDGFXAZ at `0xd0c0`.
- The MSI-X table uses a strict four-dword stride per vector: vector N has address low at `0x1e000 + 4*N`, address high at `+1`, message data at `+2`, and control at `+3`. This chunk includes complete vectors 0-32 and the first dword of vector 33.

## Dependencies

- The chunk depends on the include guard and license/header comments opened before this range. The guard is not closed in this chunk.
- Consumers depend on the generated AMDGPU register-access convention where `reg*` offset macros are paired with `*_BASE_IDX` macros.
- Field definitions, masks, and bit shifts are not present here. Interpretation of individual bits requires the matching NBIF 6.3.1 mask/header files or the hardware register specification.
- The first visible VF0 line is a `_BASE_IDX` for `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64`; the corresponding offset macro is in the previous chunk.
- The MSI-X table continues after line 4955, starting with the rest of vector 33 and later vectors.

## Risks And Fragility

- This is generated hardware metadata. Manual edits to offsets or base indices can compile cleanly while causing register accesses to target the wrong PCIe/NBIF register.
- The repeated VF and EPF blocks invite off-by-one or copy/paste mistakes. A wrong 0x400 stride, VF number, or EPF number would be hard to spot in normal C compilation.
- Many macros intentionally share the same offset because they name fields within one dword. A deduplication or "duplicate cleanup" pass would be unsafe.
- The range starts and ends in the middle of logical groups. Review or merge tooling must not treat this chunk as a complete VF0 or MSI-X table description.
- Base index `5` is uniform in this chunk; changing any single `_BASE_IDX` is suspicious unless backed by register-generation data.
- The EPF1/EPF2/EPF3 differences are meaningful. Normalizing EPF2/EPF3 to EPF1, or vice versa, could incorrectly add or remove device-serial-number or USB-specific capability offsets.
- Address-block comments are not compiled, but they preserve the mapping from generated macro groups to hardware decode blocks. Moving macros across comments can mislead maintainers and generated-report tooling.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, including the missing `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_64` offset and the VF0 header/capability definitions before line 2494.
- Next chunk context is needed for the completion of `nbif_pciemsix_0_usb_MSIXTDEC`, beginning with the remaining vector 33 fields and later MSI-X vectors.
- Header-level include-guard closure and any file-level generated-source notes are outside this range.
- Bit-level behavior for PCIe capabilities, AER, DPA, ACS, PASID, ARI, RCC controls, PFC controls, and MSI-X vector control is unresolved in this offset-only chunk and must be read from matching mask/sh-mask headers or hardware documentation.
- The final per-file report should reconcile this chunk's VF/EPF/RCC/PFC/MSI-X coverage with adjacent chunks to avoid double-counting VF0 and to note that MSI-X table coverage is split.
