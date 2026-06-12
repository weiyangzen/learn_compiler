# Chunk Research: chunk_c410d03f00f0_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 10947-13775

## Scope

This chunk is part of a generated Blackfin BF607 hardware definition header. It contains preprocessor APIs for memory-mapped register addresses, bit positions, bit masks, and selected enum values for several SoC blocks: ACM, DMC/DDR, SCB, L2CTL, SEC, TRU, RCU, SPU, CGU, DPM, EFS, and the beginning of USB0. There are no C functions or runtime branches in this range; consumers get symbolic constants for MMIO access and register field construction.

The range begins in the middle of the `ACM0` register address list at `REG_ACM0_EVCTL6` and ends in the middle of `USB_POWER` enum definitions after `ENUM_USB_POWER_NO_SUSPEND`.

## APIs and Macro Surface

- `REG_*` macros map peripheral registers to fixed physical addresses. The largest address groups in this chunk are `SEC0`, `USB0`, `TRU0`, and `SPU0`, with smaller groups for `ACM0`, `DMC0`, `L2CTL0`, `RCU0`, `CGU0`, `DPM0`, and `EFS0`.
- `BITP_*` macros expose bit positions for fields within a register. Example families include `BITP_DMC_CTL_*`, `BITP_SEC_SCTL_*`, `BITP_TRU_GCTL_*`, `BITP_CGU_STAT_*`, and `BITP_USB_POWER_*`.
- `BITM_*` macros expose typed masks built through `_ADI_MSK(value,type)`. Most system/peripheral blocks use `uint32_t`; the visible USB `FADDR` and `POWER` fields use `uint8_t`.
- `ENUM_*` macros provide pre-shifted field values for selected fields, especially enable/disable, lock/unlock, reset/no-reset, error/no-error, mode, and clock/divider choices. These appear heavily in `DMC`, `SEC`, `CGU`, and `USB_POWER`.

## Register Blocks Covered

- ACM: completes visible event control/time/order register addresses and defines control, timing, status, event status/mask, missed event status/mask, event control, and event order masks. Several status bits are documented as W1C.
- DMC/DDR: defines DDR memory controller registers and masks for control, status, efficiency, priority IDs, SDRAM configuration, timing registers, mode-register shadows, DLL control, PHY controls, and pad drive/power settings.
- SCB: defines system crossbar arbitration read/write registers for SCB0-SCB11 plus shared masks for arbitration slot/slave fields and slave/master interface count registers.
- L2CTL: defines L2 memory controller control/access/status registers, ECC mapping and error status fields, priority counters, refresh address fields, and error-type fields for two error ports.
- SEC: defines core interface, fault management, global, and source-interface registers. It includes 140 `SCTL` addresses and 140 `SSTAT` addresses, then shared masks for SCI status/pending/active, masks/priority, fault state, global errors, source control, and source status.
- TRU: defines 87 slave-select registers plus master trigger, error address, status, revision, and global control masks.
- RCU: defines reset control/status, core reset control/status, system-interface disable/status, software-vector lock, and boot-code masks.
- SPU: defines control/status and 86 write-protect registers, with shared write-protect masks for system and core masters.
- CGU: defines clock control/status/divisor/clock-output selection masks for PLL, clock buffer, divider, and clock alignment state.
- DPM: defines dynamic power-management control/status and wake/hibernate/clock-buffer masks, including restore registers by address but no restore-register bitfield definitions in this chunk.
- EFS: defines eFUSE control/data register addresses and the single visible read-control bit.
- USB0: defines a large address map for USB core registers, endpoint-indexed views, FIFO aliases by byte/halfword/word width, host/peripheral alias registers, DMA channels, request packet counters, LPM/VBUS/PHY registers, and starts USB bitfield masks for `USB_FADDR` and `USB_POWER`.

## Control Flow and State

This chunk has no executable control flow. Control semantics are implicit in hardware state machines:

- ACM event status, missed-event status, and event ordering depend on timer triggers, event enables, W1C clearing, and order reset controls.
- DMC sequencing depends on control bits such as DRAM initialization, self-refresh, power-down, deep power-down, DLL calibration, and status acknowledgements.
- SEC has multiple state views: core pending/active/source ID, source enable/fault/interrupt state, global errors, and fault end/raise behavior.
- TRU, RCU, SPU, CGU, and DPM include lock bits that guard writes; writes while locked can surface as lock-write errors in status registers.
- USB exposes mode and signaling state through aliases for host/peripheral endpoint registers and `USB_POWER` fields such as high-speed enable/mode, reset, resume, suspend, and soft connect.

Runtime side effects occur only when other code includes this header and writes the corresponding MMIO addresses using these constants.

## Dependencies

- Every `BITM_*` and `ENUM_*` macro depends on `_ADI_MSK` being defined before or through this header's surrounding include context.
- The typed mask macros require fixed-width integer types such as `uint32_t` and `uint8_t`.
- Register address constants assume the BF607 memory map and the newlib/libgloss Blackfin support code's convention for using raw `REG_*` physical addresses.
- Hardware-specific behavior, including W1C status clearing, lock behavior, reset sequencing, PLL/divider restrictions, and USB host/peripheral aliasing, is defined by the BF607 hardware manual rather than by executable code in this file.

## Risks and Maintenance Notes

- This is a generated-style header with many patterned macros. Manual edits risk breaking address strides, alias relationships, or field widths.
- Some registers intentionally share the same address under different names, especially USB endpoint 0 and host/peripheral CSR aliases. Deduplicating these would lose semantic names used by different driver modes.
- `uint8_t` masks in the USB section differ from the common `uint32_t` masks used by most blocks; code that assumes all masks are 32-bit may mishandle USB byte registers.
- W1C fields in ACM and error/status fields in SEC, TRU, RCU, SPU, CGU, and DPM require careful write patterns. Read-modify-write on W1C or lock/error registers can unintentionally clear or trigger hardware state.
- Lock bits at bit 31 recur across SEC, TRU, RCU, SPU, CGU, DPM, and L2CTL access-control registers. Configuration code must account for lock state before changing protected fields.
- Clock, reset, power, DDR, and USB fields represent high-impact hardware state. Incorrect constants can cause hangs, memory instability, lost interrupts, or broken enumeration rather than ordinary software exceptions.

## Unresolved Cross-Chunk References

- The `ACM0` register address list starts before line 10947; this chunk only covers `EVCTL6` onward plus subsequent ACM field masks.
- The USB bitfield section continues after line 13775. This chunk stops before completing `USB_POWER` and before masks for the rest of the USB0 register set.
- The definitions of `_ADI_MSK`, include guards, fixed-width type includes, and any volatile MMIO accessor helpers are outside this chunk.
- Consumers that use these macros, including startup, board support, interrupt setup, clock/power configuration, DDR initialization, and USB support code, are outside this chunk.
