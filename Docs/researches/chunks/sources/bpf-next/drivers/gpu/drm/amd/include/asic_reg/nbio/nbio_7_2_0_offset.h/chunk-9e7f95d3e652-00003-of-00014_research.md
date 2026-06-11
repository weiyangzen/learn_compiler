## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial header chunk defining AMD NBIO 7.2.0 register offset macros for PCIe/BIF/RCC-related address blocks. The file is data-only C preprocessor source: it exposes symbolic register names and base-index macros, with no functions, structs, includes, or executable logic visible here.

Purpose: provide stable symbolic offsets for AMDGPU register access code. Each `reg...` macro maps a hardware register name to a word-style hexadecimal offset, and each matching `..._BASE_IDX` macro maps to base index `5`, likely consumed by common register read/write helpers elsewhere.

Important symbols/configuration visible:
- `regBIF_CFG_DEV0_RC0_*`, `regBIF_CFG_DEV1_RC0_*`, `regBIF_CFG_DEV2_RC0_*`: PCI config-space style root-complex/device registers, including vendor/device IDs, command/status, BARs, bridge windows, PCIe capabilities, MSI, AER, ACS, Data Link Feature, 16GT PHY, equalization, and lane margining registers.
- DEV1 starts at offsets `0x0400...`; DEV2 starts at `0x0800...`, mirroring the DEV0 layout from earlier in the file.
- `regBIF_BX_PF1_MM_INDEX`, `regBIF_BX_PF1_MM_DATA`, `regBIF_BX1_PCIE_INDEX/DATA`: indirect MMIO/PCIe index-data access registers.
- `regBIF_BX1_BIOS_SCRATCH_*`, `regBIF_BX1_SBIOS_SCRATCH_*`: BIOS/SBIOS scratch registers.
- `regRCC_STRAP*`, `regRCC_DEV*`, `regRCC_EP_*`, `regRCC_DWN_*`, `regRCC_DWNP_*`: strap, endpoint, downstream, downstream-port, and RCC control register offsets across device/port variants.
- `regBIF_BX1_*` and `regBIF_BX_PF1_*`: BIF control, interrupt, doorbell, HDP coherency flush/invalidate, mailbox, VF enable/status, ring buffer, GPUIOV, and pad-control registers.
- `regBIFC_*`, `regNBIF_STRAP_BIOS_CNTL`, `regMISC_SCRATCH`, `regINTR_LINE_*`: miscellaneous NBIF/BIFC control, interrupt, DMA attribute override, and error-log registers near the end of the chunk.

Dependencies: none visible in this chunk beyond C preprocessor consumers. The macros are intended to be included by driver code that knows how to combine register offsets with base indices and address block bases. Address block comments document hardware block names and base addresses, but the macros themselves carry only offsets and `BASE_IDX`.

Integration role: this header is part of AMDGPU ASIC register metadata. It lets implementation code avoid hard-coded numeric offsets when programming NBIO PCIe, virtualization, mailbox, doorbell, reset, power, and error-handling hardware paths.

Risks:
- Many distinct symbolic names intentionally alias the same offset, reflecting packed hardware registers or different bitfields in one register. Consumers must use matching mask/shift definitions from other headers; these offset macros alone are insufficient for safe field manipulation.
- The layout is highly repetitive across devices/functions. Copy-generation errors would be hard to notice manually, especially around DEV0/DEV1/DEV2 offset deltas and EPF strap numbering.
- This chunk begins mid-file and ends truncated at `regBIFC_GSI_CNTL`, so include guards, earlier DEV0 declarations, trailing declarations, and related masks are not visible.
- Base index `5` is uniform in this chunk; code assuming that globally should still verify other chunks/files.

Study notes: read this as generated hardware ABI data, not hand-authored logic. The key pattern is address-block comment, base address comment, then `regNAME` plus `regNAME_BASE_IDX`. For PCIe capability areas, offsets follow config-space-like sequencing; for RCC/BIF blocks, offsets cluster by device, endpoint/downstream role, PF/VF virtualization, straps, and mailbox/HDP coherency operations.
