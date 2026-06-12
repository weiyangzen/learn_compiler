# Chunk Research: chunk_313ea02a2412_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Line range: 6017-9170

## Scope And Role

This chunk is a middle slice of an AMDGPU NBIO 7.9.0 register-offset header. It contains only preprocessor constants: register/config-space offset macros and their companion `_BASE_IDX` macros. There are no C functions, structs, enums, includes, or executable control flow in this range.

The chunk exports part of the header's public macro API for code that programs NBIO, BIF, RCC, GDC, IOHUB, IOMMU L2, RAS, PCIe root-complex config space, and SR-IOV VF config/register windows. Consumers are expected to include the whole header and use these names with AMDGPU register access helpers that combine a symbolic register offset with the matching base index.

## API Surface

The visible API is a dense set of `#define` constants. In this chunk there are 2,954 `#define` lines: 1,894 value macros and 1,060 `_BASE_IDX` companion macros. Most value macros use the `reg...` namespace for MMIO/SMN-style registers; PCI configuration-space offsets use `cfg...`, mainly `cfgBIF_CFG_DEV0_*`.

The chunk starts inside a previous address-block table with AID PF base-address and BIFC doorbell/NBIO control definitions, including:

- `regAID1_XCC1_PF_BASE_ADDR` through `regAID3_XCC1_PF_BASE_ADDR`
- `regNBIF_RRMT_CNTL`
- `regBIFC_DOORBELL_ACCESS_EN_PF` and `regBIFC_DOORBELL_ACCESS_EN_VF0` through `VF7`
- BIFC/NBIF control, performance counter, PASID, power-gating, SDP, virtual-wire, timeout-detection, and A2S registers from offsets around `0xe800` through `0xeb05`

After that partial opening, the chunk contains complete or mostly complete address blocks:

- RCC downstream/downstream-port/endpoint/device BIFDEC1 blocks at base `0x10120000`, with `regRCC_DWN_*`, `regRCC_DWNP_*`, `regRCC_EP_*`, and `regRCC_DEV0_*` offsets for PCIe control, straps, DPA power allocation, LTR, requester ID, peer address ranges, bus numbering, and link/common control.
- BIF BX system and PF/VF decode blocks at base `0x10120000`, with `regBIF_BX1_*`, `regBIF_DOORBELL_*`, `regBIF_BUSNUM_*`, `regBIF_VF_RB_*`, `regBIF_OUTSTANDING_*`, `regBIF_SBIOS_SCRATCH_*`, and mailbox/HDCP/interrupt/pending-control style registers.
- RCC strap block `aid_nbio_nbif0_rcc_strap_BIFDEC1:1`, including strap, fuse, bifunction, BAR, interrupt, DPA, speed, and PCIe capability-adjacent macros.
- GDC/SION/GDC reset/security blocks, including `regS2A_*`, `regGDC1_*`, `regHST_SION_*`, `regGDC_RST_*`, and related control/status macros.
- Syshub direct MMREG and IOHUB NB config/misc/RAS config blocks, including NB memory aperture/top-of-DRAM, CAM, DMA-drop logs, trap request/response windows, trap matchers `TRAP0` through `TRAP15`, parity/RAS status and action controls, poison/syncflood/NMI/APML controls, and PCIe port A-G/NBIF1 event macros.
- Device-indirect and root-bridge indirect config windows, with one steering-control macro per `PCIE0devindcfg0` through `PCIE0devindcfg6`, `NBIF1devindcfg0`, `intSBdevindcfg0`, and three RC SMN index/data macros per `PCIE0rcbdg_indcfg0` through `PCIE0rcbdg_indcfg6` plus `NBIF1rcbdg_indcfg0`.
- IOMMU L2A and L2B-indexed config blocks, with `regL2_*`, `regL2A_*`, `regL2B_*`, and `regPPR_CONTROL` offsets for performance counters, cache/TLB controls, credit controls, page-size controls, power/clock gating, ECO, and error-rule controls.
- PCI config-space tables for `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV0_EPF0_VF0_*` through `VF7_*`, covering standard PCI header offsets, PCIe capability offsets, MSI/MSI-X, vendor-specific extended capability, AER status/mask/severity/header-log/TLP-prefix-log fields, ATS, and ARI.
- VF0 BIF/RCC per-function register blocks at the end of the chunk, including `regBIF_BX_DEV0_EPF0_VF0_*` mailbox, HDP flush, doorbell aperture, BME/atomic error, MM_INDEX/MM_DATA, and RCC config/memsize/function identifier macros.

The final visible address block, `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2`, begins at line 9168 and only exposes `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO` within this chunk. Its remaining vector/PBA definitions continue in the next chunk.

## Control Flow

There is no runtime control flow. The only sequencing is declarative:

1. Address-block comments name the hardware decode region and usually state a base address.
2. Each hardware register/config field is emitted as a value macro.
3. Most `reg...` value macros are followed immediately by `<name>_BASE_IDX`, identifying the register-access base index used by generated AMDGPU access macros.
4. `cfg...` PCI config-space macros mostly do not have `_BASE_IDX` companions because they are plain config offsets within a PCI function's config space.

Ordering still matters for human and generated-code maintenance. Blocks group related registers and repeated VF/port tables appear in monotonic order. Consumers should not infer behavior from order, but table generators and review tooling may rely on these blocks staying coherent.

## State And Data Model

This header fragment models hardware state as symbolic offsets, not software-owned state. The important data relationships are:

- Register access base index `8` dominates most NBIO/RCC/BIF/IOHUB definitions in this chunk. Other visible base indices include `0`, `1`, `2`, `4`, and `5`, matching different register aperture families inherited from the full header's generated address map.
- The same offset can intentionally have multiple names where a hardware register overlays multiple capability fields. Examples in this chunk include DPA and PME fields around RCC EP offsets `0x8d6a`-`0x8d72`, and PCI MSI fields such as `MSI_MSG_ADDR_HI`/`MSI_MSG_DATA`, `MSI_MASK`/`MSI_MSG_DATA_64`, and `MSI_MASK_64`/`MSI_PENDING`.
- PCI config tables for VF0 through VF7 are structurally identical. The macro prefix selects a virtual function, while the offset values remain the same within each function's config-space view.
- RAS and trap blocks encode repeated numbered resources: `TRAP0` through `TRAP15`, `TRAP_REQUEST_DATA0` through `DATA15`, `TRAP_RESPONSE_DATA0` through `DATA15`, and PCIe port event groups for ports A-G plus NBIF1 port A.
- Several block comments show large external base addresses such as `0x13b10000`, `0x13b20000`, `0x13b31000`, `0x15700000`, and `0x13f01000`, while the macros themselves expose encoded offsets such as `0xe84000`, `0xe88000`, `0xe8c403`, `0x1580000`, and `0xf80448`.

## Dependencies

This chunk has no direct source-level dependencies other than the enclosing header guard and the rest of the generated header. Practical dependencies are external:

- AMDGPU NBIO/BIF/RCC code includes this header to obtain symbolic offsets for ASIC version 7.9.0.
- Register access helpers in the driver depend on `_BASE_IDX` values being paired correctly with `reg...` offsets.
- PCIe/SR-IOV paths depend on the `cfgBIF_CFG_DEV0_RC_*` and `cfgBIF_CFG_DEV0_EPF0_VF*_ *` offsets matching the hardware PCI config layout.
- RAS, IOMMU, interrupt, power-management, doorbell, mailbox, trap, and performance-monitoring code may depend on subsets of these macros by name.

The bitfield masks/shifts are not in this offset header. They are usually supplied by a matching `_sh_mask.h` generated header or by local driver code. Correct use therefore requires combining this file with the matching mask header and the driver's ASIC-specific register-access conventions.

## Risks

- Because this is generated hardware-address data, a wrong constant can cause register accesses to hit the wrong hardware block. That risk is high for overlapping names because duplicate offsets are sometimes intentional and sometimes could hide generator mistakes.
- The chunk boundary cuts through tables at both ends. The starting AID/BIFC block began before line 6017, and the final VF0 GFXMSIX block continues after line 9170. A merged report should not treat either as complete based only on this chunk.
- The VF0-VF7 config-space tables are repetitive. Manual edits are error-prone: one missing or shifted offset in a single VF table would be easy to miss by visual review.
- `cfg...` MSI aliases deliberately reuse offsets for 32-bit and 64-bit MSI layouts. Consumers must choose the right symbolic name for the active capability encoding instead of assuming every macro maps to a unique storage location.
- The address-block `aid_nbio_nbif0_rcc_strap_BIFDEC1:1` contains a colon suffix. Any tooling that parses address-block names using simple identifier assumptions may mishandle this block name.
- Some names use mixed prefix conventions such as `regPCIE0PortA...`, `regParity...`, `regErrEvent...`, and `cfgIRQ_BRIDGE_CNTL`. Consumers that generate lookup tables from prefixes should not assume all register macros start with a small fixed set of subsystem prefixes.

## Unresolved Cross-Chunk References

- Lines before 6017 contain the file prologue and the beginning of the address map, including the block that defines AID/VF base-address macros immediately preceding the first visible line here. The first visible macro, `regAID1_XCC0_PF_BASE_ADDR_BASE_IDX`, is the `_BASE_IDX` companion for a value macro outside this chunk.
- The opening BIFC/NBIO register sequence likely belongs to an address block whose comment appears in the previous chunk; this chunk alone does not identify that block's base address.
- The final `aid_nbio_nbif0_rcc_dev0_epf0_vf0_BIFDEC2` block is incomplete in this chunk. Later lines define the rest of the GFXMSIX vector address/data/control and PBA macros.
- Matching bitfield mask/shift definitions are outside this file or in another generated header and are required to understand individual register fields beyond their offsets.
- Runtime call sites that consume these symbols are outside this chunk; this report can identify exported macro names and hardware domains but not which driver paths actively read or write each register.
