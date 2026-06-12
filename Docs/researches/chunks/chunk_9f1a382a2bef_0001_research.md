# Chunk Research: chunk_9f1a382a2bef_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 1-4659

## Scope

This chunk is the opening section of the generated-style BIF 5.1 register field header. It defines preprocessor constants for register bit masks and shifts only; there are no C functions, structs, enums, inline helpers, or executable branches. Its public API is the macro namespace consumed by AMD GPU driver code that reads, writes, masks, and shifts BIF/PCIe hardware registers.

The chunk begins with the MIT-style AMD copyright/license block and include guard `BIF_5_1_SH_MASK_H`, then exports thousands of `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants. Each field is represented as a raw hexadecimal mask plus the bit position used to normalize or place the field value.

## APIs and Register Surface

Primary exported API pattern:

- `X__Y_MASK`: bit mask for field `Y` in register `X`.
- `X__Y__SHIFT`: right/left shift count for field `Y`.
- `_IND` suffixed register names mirror many base BIF definitions for indirect register access.

Major register families visible in this chunk:

- Basic MMIO and indirect-access windows: `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`, plus `_IND` variants and `NB_GBIF_INDEX`/`NB_GBIF_DATA`.
- BIF bus/configuration controls: `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, aperture sizing, `MM_CFGREGS_CNTL`, scratch registers, and reset enable/control registers.
- Debug and observability: `HW_DEBUG`, `BIF_DEBUG_CNTL`, `BIF_DEBUG_MUX`, `BIF_DEBUG_OUT`, `PCIE_HW_DEBUG`, `PCIEP_HW_DEBUG`, last-TLP capture, PRBS counters/status, performance counter controls, and lane/state history registers.
- Coherency and flush controls: HDP register/memory flush controls, GPU HDP flush request/done bits, garlic flush controls, address ranges, per-engine flush request/done bits, and remap registers.
- Doorbell/XDMA/peer/BUSNUM/DEVFUNC register groups: global doorbell apertures, XDMA bounds, peer frame-buffer offsets, bus number lists, dev/function ID lists, and routing/check controls.
- BACO and power/reset infrastructure: `BACO_CNTL`, `BACO_CNTL_MISC`, analog isolation, memory type, VDDGFX stall/compare ranges, refclk timers, clock powerdown timers, RFE soft reset/powerdown status, and BIF memory shutdown controls.
- PCI configuration space and capabilities: vendor/device IDs, command/status, revision/class/header/BIST, BARs, ROM BAR, capability pointers, PMI, PCIe capability, MSI, vendor-specific capability, VC resources, serial number, AER, BAR sizing, power budget, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, and LTR capability fields.
- PCIe core/port/link internals: `PCIE_CNTL`, config/debug/interrupt/status, RX/TX controls, attribute overrides, CI controls, LC state/status, WPR reset control, PHY/port status, OBFF, LTR, performance counters, strap registers, PRBS test registers, TX/RX credits, error controls, link-control, training, width, speed, CDR, lane disable/corruption, equalization coefficient controls, and link-state trace registers.

Known direct consumers visible outside this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/iceland_ih.c`, which includes this file, and ASIC/power-management code that uses these masks to read link speed or manipulate bus control fields. Examples found in the tree include `cik.c` and `si_dpm.c` using `BUS_CNTL__BIOS_ROM_DIS_MASK` and `PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A caller includes this header, often alongside a register-offset header such as the matching BIF register definition file.
2. Driver code reads a 32-bit register with an ASIC-specific accessor.
3. Code applies the exported mask and shift to extract a field, or clears/sets bits by combining a mask with shifted data.
4. A write accessor commits the updated register value to the GPU.

Because the macros are raw constants, sequencing requirements are outside this file. For example, link-speed changes, reset pulses, flush request/done polling, BACO transitions, and PCIe capability programming depend on callers using the right register offsets, ordered writes, waits, and hardware state checks.

## State and Side Effects

This header stores no software state. It describes mutable hardware state in the BIF and PCIe blocks. Fields in this chunk represent:

- Enable/disable state: ROM access, VGA access, MM indirect access, framebuffer read/write, doorbell monitoring, bus mastering, MSI, ACS/ATS/PASID/PRI/TPH/LTR features, link training, link speed changes, power-management features, and reset paths.
- Status and latched error state: PCI status errors, AER corrected/uncorrected status, link status, link bandwidth changes, PRBS lock/error counters, RFE timeout status, powerdown status, and flush completion bits.
- Address/range state: MM index offsets, BARs, peer ranges, doorbell apertures, garlic flush start/end ranges, coherency remap addresses, MSI addresses, multicast base addresses, and VDDGFX register compare windows.
- Timing/threshold state: interrupt delay counters, hang protection, refclk stop timers, PLL powerdown timers, reset pulse width, credit thresholds, replay/ACK timers, link training timers, equalization timers, and RFE clock/setup/timeout timers.

Side effects arise only when callers write hardware registers using these masks. Several fields are likely write-one-to-clear, initiate-action, or latch-clear style controls by naming convention, such as `DOORBELL_INTERRUPT_CLEAR`, `WPTR_OVERFLOW_CLEAR`, `LC_INITIATE_LINK_SPEED_CHANGE`, `LC_CLR_FAILED_SPD_CHANGE_CNT`, `BIF_RESET_EN*`, and reset/soft-reset trigger fields.

## Dependencies

Compile-time dependencies are minimal:

- Standard C preprocessor support for `#ifndef`, `#define`, and numeric constants.
- Matching register-offset/name headers are required by callers; this file provides field masks/shifts but not register addresses.
- Callers must know whether a register is accessed through normal MMIO, PCIe-port accessors, indirect MMIO, or NB GBIF index/data windows.
- Hardware semantics come from the BIF 5.1 ASIC register specification. This file does not document access permissions, reset defaults, write-one-to-clear behavior, polling requirements, or safe sequencing.

Runtime dependencies are entirely external: AMDGPU register access helpers, ASIC families using BIF 5.1, PCIe configuration rules, and platform firmware/SMU interactions for BACO, clocking, reset, and power management.

## Risks

- Mask/shift mismatch is high impact. These constants directly control hardware bitfields; a bad value can read the wrong status bit or write unrelated control bits.
- There are repeated field names ending in `_MASK_MASK`, such as `BF_ANA_ISO_CNTL__BF_ANA_ISO_DIS_MASK_MASK` and AER mask-register fields. This is intentional from the generator's field naming, but it is easy for humans or scripts to treat as a duplicate suffix error.
- Base and `_IND` namespaces are similar but not always identical. For example, the indirect garlic flush section omits the visible `GARLIC_FLUSH_ADDR_START_*` and `GARLIC_FLUSH_ADDR_END_*` groups present in the base namespace in this chunk. Consumers must not assume perfect one-to-one mirroring.
- `NB_GBIF_INDEX` and `NB_GBIF_DATA` appear twice in this line range, first around the transition from `_IND` BIF register definitions to PCIe index/data definitions and again near the later BIF clock/reset section. Repeated identical macro definitions compile if the replacement text is unchanged, but they are fragile for generators and diff review.
- Link-control and reset fields are especially sensitive: `PCIE_LC_SPEED_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_TRAINING_CNTL`, `BIF_RESET_EN`, `BIF_RESET_CNTL_IND`, and RFE soft-reset/powerdown fields can affect link availability or device reset behavior if used incorrectly.
- Several fields expose test/debug/error-injection behavior, including PRBS controls, `PCIE_ERR_CNTL` generated CRC/ECRC errors, debug muxes, and forced equalization coefficients. These should remain isolated from normal runtime paths.
- The file contains no type safety, field width checks, or helper macros for value construction. Callers can shift oversized values into adjacent fields unless they mask values explicitly.

## Unresolved Cross-Chunk References

- The line range ends in the middle of the base `BIF_RESET_EN` register. Lines after 4659 are needed for the remaining base reset fields, likely including FLR/reset-delay fields that mirror the completed `BIF_RESET_EN_IND` block earlier in this chunk.
- Later chunks are expected to continue BIF reset/control, PIF timer, BACO miscellaneous, memory power-gating, PCIe indirect or additional mirrored register families, and the closing include guard.
- Register offsets are not in this chunk. The matching offset header, likely in the same `bif` ASIC register directory, is needed to map these mask/shift macros to actual MMIO addresses.
- Semantics for action bits, status-clear bits, reserved bits, and safe write ordering are not encoded here. They must be inferred from call sites, hardware manuals, or sibling ASIC generation headers.
- Whole-file merge should reconcile duplicate `NB_GBIF_INDEX`/`NB_GBIF_DATA` definitions and confirm whether repeated blocks are generator artifacts or intentional exposure in multiple address spaces.

