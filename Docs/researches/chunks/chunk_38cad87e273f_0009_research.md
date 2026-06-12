# Chunk Research: chunk_38cad87e273f_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, lines 19470-21886.

## Scope

This chunk is a generated AMD NBIO 7.2.0 register-offset header segment. It contains preprocessor `#define` constants only: register-name to offset mappings plus a paired `<register>_BASE_IDX` macro for each visible register macro. No C functions, structs, enums, inline helpers, or executable logic are defined in this range.

The range contains 1,175 distinct visible register-name macros after collapsing paired `_BASE_IDX` definitions. Every `_BASE_IDX` value observed in this chunk is `5`, so consumers must combine these offsets with base-index `5` according to the register-access conventions used by the surrounding AMDGPU ASIC headers.

## APIs And Macro Surface

The public surface is the macro namespace exposed by this header. Important macro families visible in this chunk include:

- `regTRAP_*`: trap request, request data strobes/data, response control/data, and indexed `regTRAP0_*` through `regTRAP15_*` comparator/control windows.
- `regSB_*` and `regMCA_SMN_INT_*`: secondary-bus bridge configuration and MCA/SMN interrupt request aperture/control registers.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `regSYNCFLOOD_STATUS`, `regNMI_STATUS`, `regPOISON_*`, `regAPML_*`: IO hub RAS, parity, poison, NMI/sync-flood, and APML status/control registers.
- `regBIF_BX_PF2_*` and `regBIF_BX2_*`: NBIF/BIF indirect MM index/data windows, BIOS scratch registers, interrupt controls, MMIO remap CAM registers, BIF reset/power/BACO controls, doorbell controls, VF access status/enables, HDP flush controls, mailbox buffers, and GPUIOV configuration-size registers.
- `regRCC_STRAP3_*`, `regRCC_EP_DEV0_3_*`, `regRCC_DWN_DEV0_3_*`, `regRCC_DWNP_DEV0_3_*`, `regRCC_DEV0_EPF0_1_*`, and `regRCC_DEV0_2/3_*`: RCC strap, endpoint, downstream-port, PF/VF, GPUIOV, requester-id, peer, and link-control registers.
- `regGDC1_*`: GDC/NGDC SDP, SHUB, doorbell-range, ATDMA, S2A, early wake, power-gating, and SHUBCLK DPM controls.
- `regBIFPLR0_1_*` and `regBIFPLR1_1_*`: PCIe config-space register layouts for two BIFPLR instances, including standard PCI/PCIe config header fields, PM/MSI/SSID/MSI-map/vendor/VC/AER/secondary/ACS/MC/L1PM/DPC/RP-PIO/ESM/DLF/16GT/margining/CCIX capability windows.

Several macros are aliases to the same address because they name different fields or logical views inside one config dword. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, multiple byte-sized class/revision fields, PCIe control/status pairs, MSI address/data aliases, ACS capability/control aliases, DPC status/source aliases, ESM header/status aliases, and per-lane equalization or margining control/status aliases packed into shared dwords.

## Address Blocks

Visible block comments identify the following address regions:

- Lines 19814-19815: `nbio_iohub_nb_security_security_cfgdec`, base `0x13b18000`; this block has no register macros in the visible range.
- Lines 19818-20115: `nbio_iohub_nb_rascfg_ras_cfgdec`, base `0x13b20000`; RAS/parity/action/poison/APML registers, offsets roughly `0xe88000` through `0xe88372`.
- Lines 20118-20125: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, base `0xd0000000`; PF MM index/data registers at `0x2ffc0000` and nearby offsets.
- Lines 20128-20223: `nbio_nbif0_bif_bx_SYSDEC`, base `0xd0000000`; BIF PCIE indirect index/data, BIOS scratch, interrupt, and MMIO CAM registers.
- Lines 20226-20227: `nbio_nbif0_syshub_mmreg_syshubdec`, base `0xd0000000`; no register macros in the visible range.
- Lines 20230-20309: `nbio_nbif0_rcc_strap_BIFDEC1`, base `0xd0000000`; RCC strap registers for BIF, dev0 port, and dev0 EPF0/EPF1.
- Lines 20312-20385: `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, base `0xd0000000`; endpoint PCIe scratch/control/status, DPA, PME, TX/RX, error, and link-speed controls.
- Lines 20388-20409: `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, base `0xd0000000`; downstream PCIe reserved/scratch/control/strap registers.
- Lines 20412-20425: `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, base `0xd0000000`; downstream-port PCIe error/RX/link/strap/LTR controls.
- Lines 20428-20459: `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`, base `0xd0003480`; EPF0 error log, doorbell aperture, config memsize/reserved, and IOV function identifier aliases.
- Lines 20462-20547: `nbio_nbif0_rcc_dev0_BIFDEC1`, base `0xd0000000`; RCC error/BACO/reset/VDM/margin/GPUIOV/host VM/config/peer/busnum/link/LTR registers.
- Lines 20550-20695: `nbio_nbif0_bif_bx_BIFDEC1`, base `0xd0000000`; BIF strap, reset, interrupt, doorbell, FB, BACO, LUT, VF, HDP remap, ring-buffer, mailbox-index, GPUIOV size, pad, and power controls.
- Lines 20698-20751: `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, base `0xd0000000`; PF BME/atomic/doorbell/HDP/mailbox/VMHV mailbox controls.
- Lines 20754-20817: `nbio_nbif0_gdc_GDCDEC`, base `0xd0000000`; GDC/NGDC and doorbell-range controls.
- Lines 20820-20923: `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, base `0xd0000000`; GFX MSI-X vector table aliases and PBA aliases.
- Lines 20926-21471: `nbio_pcie0_bifplr0_cfgdecp`, base `0xfffe00009000`; first PCIe port config/capability space, including PCIe 20GT/25GT CCIX extensions before the next block.
- Lines 21474-21886: `nbio_pcie0_bifplr1_cfgdecp`, base `0xfffe0000a000`; second PCIe port config/capability space through part of its 16GT and margining capability range.

The chunk also begins before any visible address-block comment, inside a preceding block containing `regTRAP_*`, `regSB_*`, and `regMCA_SMN_INT_*` offsets.

## Control Flow

There is no runtime control flow. Inclusion of this header contributes compile-time symbolic constants. Runtime behavior is supplied by external AMDGPU code that includes the header and passes these macros to register read/write helpers, indirect access helpers, or generated register field macros from companion headers.

The only meaningful ordering in this chunk is the generated register-address ordering. Some families are contiguous sequences (`TRAP0` through `TRAP15`, `PARITY_ERROR_STATUS_*_GRP0` through `GRP7`, BIOS scratch 0-15, LUT 0-15, MSI-X vector entries, PCIe lane 0-15 registers), and consumers may rely on the individual macro names rather than deriving offsets arithmetically.

## State Model

The macros describe hardware state, not software-owned storage. Visible state categories include:

- Trap request/response state and trap comparator/mask windows for addresses and commands.
- Secondary-bus bridge configuration and MCA/SMN interrupt request state.
- RAS/parity status, counters, severity controls, poison masks/status, sync-flood/NMI status, and APML controls.
- BIF/NBIF scratch, interrupt, reset, BACO, power, doorbell, frame-buffer enable, GPUIOV, VF access, mailbox, and HDP coherency/flush state.
- RCC endpoint/downstream/host/peer/IOV routing state, including bus-number capture/list registers and peer frame-buffer offsets.
- GDC/NGDC doorbell-range, SDP/SHUB, ATDMA, power-gating, and SHUBCLK DPM counters/weights.
- PCIe config-space state for BIFPLR0 and BIFPLR1, including standard PCI header fields and extended capabilities for AER, ACS, multicast, L1 PM substates, DPC, RP PIO, ESM, DLF, 16GT link, margining, and CCIX where visible.

Because many names map to the same offset, the effective bit layout depends on companion mask/shift headers or hardware documentation, not this offset header alone.

## Dependencies

This chunk depends on the broader generated AMD ASIC register-header ecosystem:

- Companion headers for bit masks and shifts are required to interpret field-level meaning safely.
- Register access call sites must know that `_BASE_IDX` value `5` selects the correct register aperture/base in the AMDGPU access layer.
- Callers must use the correct access method for each address class. The chunk mixes lower NBIO offsets such as `0xe88000`, indirect/decoded BIF offsets such as `0x2ffc0e55`, and large PCIe config-space offsets such as `0x3fff7bfc2800`.
- The block comments and macro prefixes imply dependencies on NBIO, BIF/NBIF, RCC, GDC, RAS, SMN/MCA, HDP, doorbell, GPUIOV/SR-IOV, MSI/MSI-X, and PCIe capability management code elsewhere in the driver.

## Risks

- The line range starts mid-block at `regTRAP_REQUEST1`; `regTRAP_STATUS` and `regTRAP_REQUEST0` are immediately before this chunk, so a per-file summary must merge with the prior chunk to avoid presenting the trap block as starting at request 1.
- The line range ends mid-`BIFPLR1_1` PCIe margining sequence at `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS`; the rest of BIFPLR1 margining and later capability registers continue after this chunk.
- Multiple logical registers intentionally share one offset. Treating macro names as unique storage locations would be wrong for PCI config dword aliases, MSI-X triplicate aliases, EPF0 PF/VF aliases, and packed lane controls.
- Some address constants are wider than 32-bit source literals, notably the `0x3fff7bfc....` PCIe config offsets. Consumers must store offsets in types large enough for the local AMDGPU register-access helpers.
- Empty visible address blocks (`security_cfgdec`, `syshubdec`) should not be mistaken for absent hardware; their registers may be outside this chunk or intentionally omitted in the generated file.
- The header is generated-style data. Manual edits risk desynchronizing names, offsets, and `_BASE_IDX` pairs from hardware definitions.

## Unresolved Cross-Chunk References

- Previous chunk: owns the beginning of the trap/security-adjacent block before line 19470, including the address-block comment for the initial visible `regTRAP_*`, `regSB_*`, and `regMCA_SMN_INT_*` macros and the missing `regTRAP_REQUEST0`/`regTRAP_STATUS` context.
- Next chunk: owns the continuation of `nbio_pcie0_bifplr1_cfgdecp` after line 21886, including the remainder of BIFPLR1 PCIe margining lanes and subsequent extended capabilities.
- Companion mask/shift headers and runtime register-access code are needed to resolve bitfield semantics, valid read/write direction, reset values, side effects, and sequencing constraints for all macros in this chunk.
