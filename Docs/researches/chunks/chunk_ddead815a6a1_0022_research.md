# Chunk Research: chunk_ddead815a6a1_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 51444-54410

## Scope And Purpose

This chunk is part of the generated AMD NBIO 4.3.0 shift/mask header. It exports C preprocessor constants for NBIO/RCC PCIe register bitfields and for a large generic PCIe MSI-X table. There are no functions, types, variables, branches, loops, or executable statements in this range.

The public API is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that same field.
- Comment lines such as `//RCC_DWN_DEV0_1_DN_PCIE_CNTL` and `// addressBlock: ...` group generated macros by register or address block.

The requested range is not aligned to full register groups. It starts inside `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`, after the register comment and the first three shift macros, and ends at the `//PCIEMSIX_VECT232_CONTROL` comment before the corresponding control field macros.

## Register Family Map

- Lines 51444-51450: tail of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`. This visible tail includes shifts for `TX_F1_TPH_DIS` and `TX_F2_TPH_DIS`, plus masks for `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and function TPH-disable bits `TX_F0_TPH_DIS` through `TX_F2_TPH_DIS`.
- Lines 51451-51508: endpoint-side `RCC_EP_DEV0_1` PCIe controls. These define requester ID fields, AER/error-reporting controls, receive error-ignore and timeout controls, TPH disable, and link speed strap fields for Gen2 through Gen5.
- Lines 51511-51561: `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC` downstream decode/control registers. These cover reserved and scratch full-register fields, downstream PCIe control, extended-tag override, FLR extend mode, bus control, config decode to hidden Gen-specific registers, function strap fields, miscellaneous strap fields, and master completion timeout strap enable.
- Lines 51564-51610: `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC` downstream port PCIe registers. These define error control/status-clear fields, receive error/timeout policy fields, link speed straps, link-control notification disables, multifunction strap, and a full 32-bit LTR message-info register from the endpoint.
- Lines 51617-54399: complete MSI-X table field definitions for `PCIEMSIX_VECT0` through `PCIEMSIX_VECT231`. Each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` registers with repeated field layouts.
- Lines 54401-54410: partial `PCIEMSIX_VECT232` definitions. `ADDR_LO`, `ADDR_HI`, and `MSG_DATA` fields are complete; the range ends on the `CONTROL` register comment before `MASK_BIT` shift/mask definitions.

## API Surface

The RCC endpoint and downstream macros expose bit encodings for PCIe policy and status controls:

- `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`: requester transaction attributes such as SNR/RO override and per-function TPH disable bits.
- `RCC_EP_DEV0_1_EP_PCIE_TX_REQUESTER_ID`: function, device, and bus portions of the PCIe requester ID.
- `RCC_EP_DEV0_1_EP_PCIE_ERR_CNTL`: endpoint error-reporting disable, AER header-log timeout, immediate error message sending, poisoned advisory nonfatal strap, and AER header-log timer-expired bits for functions 0-7.
- `RCC_EP_DEV0_1_EP_PCIE_RX_CNTL`: receive-side policy bits for ignoring max-payload, traffic-class, prefix, invalid PASID, non-PASID unsupported-request, and completion-timeout errors, plus receive TPH disable.
- `RCC_EP_DEV0_1_EP_PCIE_LC_SPEED_CNTL` and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL`: link speed enable straps for PCIe Gen2, Gen3, Gen4, and Gen5.
- `RCC_DWN_DEV0_1_DN_PCIE_CNTL`, `CONFIG_CNTL`, `RX_CNTL2`, `BUS_CNTL`, and `CFG_CNTL`: downstream write locking, unsupported-request reporting, LTR unsupported-request handling, extended tag override, FLR extension mode, PMI/CPL timeout behavior, and decode enables for hidden Gen2-Gen5 registers.
- `RCC_DWN_DEV0_1_DN_PCIE_STRAP_F0`, `STRAP_MISC`, and `STRAP_MISC2`: downstream function enable, memory-controller enable, MSI multi-message capability, clock power management, 64-bit master address support, and master completion timeout strap.
- `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL`: downstream port error-reporting disable, AER timeout/timer status, immediate error messages, and clear fields for received correctable, nonfatal, and fatal errors.
- `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` and `LC_CNTL2`: downstream port receive error-ignore/timeout/FLR policy and link bandwidth or data-link state notification disables.
- `RCC_DWNP_DEV0_1_PCIEP_STRAP_MISC` and `LTR_MSG_INFO_FROM_EP`: multifunction enable strap and a full-width LTR message information field.

The MSI-X table macros expose a repeated four-register per-vector layout:

- `PCIEMSIX_VECT<n>_ADDR_LO__MSG_ADDR_LO`: low 32 bits of the MSI-X message address, with shift `0x2` and mask `0xFFFFFFFC`, preserving the architectural low alignment bits.
- `PCIEMSIX_VECT<n>_ADDR_HI__MSG_ADDR_HI`: high 32 bits of the message address, full-width mask `0xFFFFFFFF`.
- `PCIEMSIX_VECT<n>_MSG_DATA__MSG_DATA`: MSI-X message data, full-width mask `0xFFFFFFFF`.
- `PCIEMSIX_VECT<n>_CONTROL__MASK_BIT`: vector mask bit at bit 0 for complete vectors 0-231.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated source order:

1. Finish endpoint transmit-control field definitions that began before line 51444.
2. Define endpoint PCIe requester ID, error, receive, and speed-control fields.
3. Define downstream decode/control fields in the `rcc_dwn_dev0` address block.
4. Define downstream port control/status fields in the `rcc_dwnp_dev0` address block.
5. Emit a mechanically repeated MSI-X table layout from vector 0 through the start of vector 232.

Runtime control flow lives in driver code that includes this header and combines these field macros with register offsets and AMDGPU register-access helpers. This header does not specify read/modify/write ordering, polling, interrupt masking sequences, or clear-bit protocols.

## State And Data Model

This range contains compile-time constants only, but those constants describe hardware state fields:

- PCIe endpoint transmit state: relaxed ordering/no-snoop override policy and per-function TPH disable state.
- PCIe requester identity state: bus/device/function encoding for generated requester IDs.
- PCIe error policy and status state: error reporting disables, AER header-log timeouts, AER timer-expired status per function, immediate error-message control, and received-error clear bits.
- Receive-path error policy: whether hardware ignores specific malformed or unsupported TLP conditions, completion timeouts, PASID errors, prefix errors, and RCB/FLR timeout behavior.
- Link capability/notification state: Gen2-Gen5 speed straps and notification-disable fields.
- Downstream decode/configuration state: hidden register decode gates, FLR extension mode, extended tag override, strap-controlled function/MSI/clock/64-bit-address capability, and LTR message handling.
- MSI-X table state: per-vector message address, message data, and mask bit for vectors 0-231, plus partial vector 232 fields.

Most masks are 32-bit `L`-suffixed integer literals. Full-register payload fields use `0xFFFFFFFFL`; these are intentional field definitions, not absent masks.

## Dependencies And Integration Points

- The direct language dependency is the C preprocessor. Consumers include this header to compile field positions and masks into register access code.
- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which maps these field names to register offsets and base indices. In the companion offset header, the visible RCC endpoint/downstream registers are base index 5, `regRCC_EP_DEV0_1_EP_PCIE_TX_CNTL` is `0xc45f`, `regRCC_DWNP_DEV0_1_PCIE_ERR_CNTL` is `0xc475`, and the MSI-X table begins at `regPCIEMSIX_VECT0_ADDR_LO` `0x1c000`.
- The companion offset header shows `regPCIEMSIX_VECT232_CONTROL` at `0x1c3a3`, also base index 5. The missing field macros for that control register are immediately after this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes both `nbio_4_3_0_offset.h` and `nbio_4_3_0_sh_mask.h`, making it the visible direct AMDGPU NBIO 4.3 consumer.
- Display resource files `dcn32_resource.c` and `dcn321_resource.c` include the NBIO 4.3 offset header, so address definitions may be shared outside `amdgpu/nbio_v4_3.c`; this chunk's shift/mask macros are directly included by the NBIO implementation file found in the visible search.
- Linux PCI/MSI-X core and AMDGPU interrupt setup own higher-level MSI/MSI-X enablement and restore sequencing. This header only exposes the hardware table field layout.

## Risks

- Boundary truncation: the `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` register is incomplete in this chunk because `TX_SNR_OVERRIDE__SHIFT`, `TX_RO_OVERRIDE__SHIFT`, and `TX_F0_TPH_DIS__SHIFT` appear before line 51444.
- Boundary truncation: `PCIEMSIX_VECT232_CONTROL` is incomplete because only the comment is inside this range; `MASK_BIT__SHIFT` and `MASK_BIT_MASK` follow after line 54410.
- Generated-data drift: a wrong mask or shift will compile cleanly but can silently corrupt PCIe/NBIO register programming.
- Offset coupling risk: these macros do not include register addresses. Pairing them with the wrong `reg...` macro, base index, or ASIC-generation offset header can target the wrong register even when the field mask is correct.
- Error-clear side effects are not represented in macro names beyond `_CLR`. Fields such as `ERR_CORR_RCVD_CLR`, `NONFATAL_ERR_RCVD_CLR`, and `FATAL_ERR_RCVD_CLR` likely require write-one-to-clear or similarly constrained access semantics from hardware documentation or driver code.
- Strap fields and hidden-register decode gates can affect PCIe capability exposure and register accessibility. Incorrect writes may alter advertised link speeds, MSI capability, function enablement, or access to Gen-specific hidden registers.
- MSI-X table fields are sensitive interrupt-delivery state. Corrupting address, data, or mask bits can misroute interrupts, mask a vector unexpectedly, or expose virtualization/resume issues.
- The repeated MSI-X block is highly regular. Manual edits are risky because vector suffixes, offsets, and field masks can be visually indistinguishable across hundreds of vectors.

## Unresolved Cross-Chunk References

- The beginning of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` is in the previous chunk, including the register comment and three missing shift definitions.
- `PCIEMSIX_VECT232_CONTROL__MASK_BIT__SHIFT` and `PCIEMSIX_VECT232_CONTROL__MASK_BIT_MASK` are in the next chunk, as are later MSI-X vectors.
- The file-level include guard, generation provenance, license header, earlier NBIO register families, and later register families are outside this requested range.
- Actual call sites, register write ordering, polling loops, interrupt enablement, MSI-X restore behavior, and PCIe error handling are implemented outside this header.
- Hardware access types, reset values, reserved-bit rules, and write-one-to-clear semantics are not encoded in this `*_sh_mask.h` chunk and must be resolved from the register database, hardware documentation, or consuming driver code.
