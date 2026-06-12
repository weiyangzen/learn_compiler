# Chunk Research: chunk_ff7e6cb18017_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 59435-61898

## Scope

This chunk is a middle slice of a generated AMD NBIO 4.3.0 register shift/mask header. It contains preprocessor constants only: no functions, structs, includes, storage, or executable branches. The visible API is the set of `#define` names that encode register field bit positions (`__SHIFT`) and masks (`_MASK`) for BIF PF1, RCC strap, GDC/SION, S2A doorbell, GDC RAS/reset/misc, SHUB, and the beginning of a PCIe PSWUS configuration-space block.

The chunk contains 2,128 `#define` lines: 1,063 shift constants and 1,065 mask constants. The slight mismatch is because the requested range starts inside the mask half of `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` and ends inside the mask half of `PSWUSCFG0_1_DEVICE_CAP2`.

## APIs And Register Surface

The macros are compile-time hardware ABI constants. AMDGPU code normally combines these `_MASK` and `__SHIFT` values with register address macros from a companion offset header, then uses register read/modify/write helpers or bitfield extraction helpers to program hardware fields.

Visible register families:

- `BIF_BX_PF1_*`: tail masks for `GPU_HDP_FLUSH_DONE`, transaction-pending bits, GFX address LUT bypass, transmit/receive mailbox data words, mailbox control/interrupt enables, and VM/HV mailbox valid/ack/data fields.
- `RCC_STRAP2_RCC_BIF_STRAP*`: BIF-level strap fields for PCIe generation disable/kill, ROM validation, VGA/BIOS ROM pins, PME and error handling, SWUS aperture options, hardware/software revision low bits, link reset behavior, DLF/PHY/margining, AP enable, ASPM, SR-IOV, VF, ATS, FLR, relaxed ordering, ECRC, and clock/power-management feature straps.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`: port-level PCIe strap fields, including link speed, lane width, hotplug/surprise-down, ASPM/L1/LTR/L1 PM substate support, completion timeout, ACS, PTM, DPC, AER, ARI, atomic operation, OBFF, and retimer/link-tuning related capabilities.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: endpoint-function strap fields for BAR sizing/type, command/status defaults, class/revision IDs, subsystem IDs, MSI/MSI-X, capabilities, PF/VF exposure, and related function-level features. The empty-comment EPF1 strap numbers 20-25 are visible as block markers with no field macros in this range.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*`: repeated client/channel SION arbitration or credit registers for read responses, write responses, requests, pool credits, burst targets, time slots, and control bits. DMA covers clients CL0-CL3; HST covers CL0-CL2.
- `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL` plus `S2A_DOORBELL_COMMON_CTRL_REG`: doorbell range/base/offset/limit and control fields for 16 entries.
- `GDC1_*`: GDC interface, clock-gating, reserved, doorbell status, ATDMA/S2A misc control, early wakeup, power-gating misc, master, and slave power-gating control fields.
- `GDCSOC_*`: RAS error response, central status, leaf control/status blocks, and leaf2 misc control fields for interrupt generation, poison/error detection, error logging, and status reporting.
- `SHUB_*`: PF FLR, VPU driver reset, link reset, hard/soft reset controls, and SDP port reset controls.
- `HST_CLK0_SW*_CL0_CNTL`: host clock switch control fields.
- `PSWUSCFG0_1_*`: beginning of a PCIe configuration-space register map: vendor/device ID, command/status, revision and class fields, cache/header/BIST, BARs, bus numbers, I/O/memory/prefetchable windows, capability pointers, ROM base, interrupt line/pin, vendor capability, adapter ID, PM capability/status, PCIe capability, device capability/control/status, link capability/control/status, and the start of device capability 2.

## Control Flow

There is no executable control flow in this chunk. The file is declarative: register comments introduce groups, and subsequent macros define each field's shift and mask.

The generated ordering gives a logical progression:

1. Finish the PF1 HDP flush-done mask block and PF1 mailbox/control registers.
2. Enter the `nbio_nbif0_rcc_strap_BIFDEC1` address block and enumerate BIF, port, and endpoint-function straps.
3. Move through SION address blocks for GDC DMA and GDC host scheduling/credit registers.
4. Define S2A doorbell entries and GDC core power, clock, reset, and RAS fields.
5. Enter the PCIe `nbio_pcie0_pswuscfg0_cfgdecp` block and map standard PCI/PCIe configuration fields until the chunk stops mid-`DEVICE_CAP2`.

Consumers provide the actual control flow by choosing which register to read or write, which mask/shift pair to apply, and which hardware sequencing rules to follow.

## State

The chunk defines no mutable software state. It models hardware state and configuration fields, including:

- Status bits such as transaction pending, mailbox valid/ack, doorbell status, RAS central/leaf status, PCIe device status, link training, negotiated link width, and current link speed.
- Configuration bits such as PCI command enables, error reporting enables, relaxed ordering, no-snoop, bridge retry, ASPM/PM controls, interrupt enables, reset controls, clock gating, power gating, and doorbell controls.
- Multi-bit values such as BAR attributes, bus numbers, memory/I/O base and limit fields, link speed/width capabilities, captured slot power, MSI/MSI-X or capability metadata, SION credit/time-slot/burst fields, and PCIe capability version/type fields.
- Strap-derived policy fields that represent hardware-reset or ROM-strap defaults rather than ordinary driver-owned runtime variables.

Several masks are 16-bit PCI configuration fields such as `0x0001L`, `0x00E0L`, or `0x8000L`; others use full 32-bit fields such as mailbox data words, strap registers, BARs, RAS controls, and GDC/SION registers.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register-header naming convention. This chunk depends on adjacent chunks of the same file for complete register blocks and on companion generated headers for register offsets.

Expected external consumers include AMDGPU NBIO/GMC/PCIe/GDC/RAS/reset code that knows:

- The matching address macros, likely from `nbio_4_3_0_offset.h` or nearby generated headers.
- Register access helpers for SMN/MMIO/PCI configuration-space reads and writes.
- Bitfield helper macros that combine a field value with `__SHIFT` and `_MASK`.
- Hardware programming rules for straps, reset registers, doorbells, mailbox handshakes, SION credits, RAS status clearing, and PCIe capability/control fields.

No local include or call dependency is visible inside this chunk because it is a middle segment of one generated header.

## Risks

- The range starts inside `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` and ends inside `PSWUSCFG0_1_DEVICE_CAP2`; treating this chunk alone as complete would drop part of both register definitions.
- These constants are hardware ABI values. A wrong mask or shift can corrupt PCIe configuration, mailbox handshakes, reset sequencing, doorbell routing, RAS reporting, or GDC arbitration behavior.
- Many strap and capability fields describe reset-time or hardware-discovered policy. Runtime code should not assume all fields are safe to write simply because masks exist.
- Reserved fields and strap bits must be preserved unless hardware documentation explicitly allows writing them.
- The repeated SION and doorbell blocks are mechanically generated and easy to desynchronize by manual editing.
- PCIe configuration fields have standard width and side-effect rules. For example, status bits may be write-one-to-clear in actual hardware even though this header only exposes masks.

## Unresolved Cross-Chunk References

- Lines 59435-59452 contain only the tail masks for `BIF_BX_PF1_GPU_HDP_FLUSH_DONE`; the comment header, all shift definitions, and earlier masks for CP and SDMA fields are in the previous chunk.
- The `nbio_nbif0_mca_nbif_mca_map`, `nbio_nbif0_gdc_sec_GDCSEC_DEC`, `nbio_nbif0_gdc_misc_GDCMISC_DEC`, `nbio_nbif0_gdc_sec_misc_GDCSEC_MISC_DEC`, and `nbio_nbif0_mca_shub_mca_map` address-block comments are visible but have no field macros in this requested range.
- `PSWUSCFG0_1_DEVICE_CAP2` is incomplete at line 61898. Remaining masks, including atomic completion, CAS128, LTR, TPH, OBFF, TLP prefix, emergency power reduction, and FRS fields, continue in the next chunk.
- Register addresses, reset defaults, access widths, side-effect semantics, and valid programming sequences are not represented in this shift/mask chunk and must be resolved from companion offset headers, driver call sites, or hardware documentation.
