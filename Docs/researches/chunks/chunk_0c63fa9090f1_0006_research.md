# Chunk Research: chunk_0c63fa9090f1_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 13733-16642

## Scope

This chunk is a BF608 generated hardware register-definition header slice. It contains C preprocessor constants only: no functions, structs, storage, or executable statements. The public surface is a flat macro namespace for memory-mapped register addresses, bit positions, bit masks, and symbolic field values.

The slice starts mid-register in the System Event Controller `SEC_CCTL` field definitions, at the `WFI` enum values, after the `LOCK` and `NMIEN` fields from the previous chunk. It then covers the remaining SEC generic bitfield definitions, complete TRU0/RCU0/SPU0/CGU0/DPM0/EFS0 address blocks and bitfield families, and the beginning of the USB0 address and USB bitfield definitions. The range ends on the separator line immediately before the `USB_EP_TXTYPE` block, so that field family is outside this chunk except for the preceding `USB_EP0_TYPE` definitions.

Within this range there are 2,154 `#define` statements: 566 `REG_*` address macros, 504 `BITP_*` bit-position macros, 506 `BITM_*` mask macros, and 578 `ENUM_*` symbolic value macros. All masks are expressed through `_ADI_MSK(value,type)`, so consumers depend on that helper and the integer typedefs supplied elsewhere in the header environment.

## APIs And Register Groups

- SEC generic fields: completes `SEC_CCTL` values for wait-for-idle, reset, and enable. Then defines `SEC_CSTAT`, `SEC_CPND`, `SEC_CACT`, `SEC_CPMSK`, `SEC_CGMSK`, `SEC_CPLVL`, `SEC_CSID`, `SEC_FCTL`, `SEC_FSTAT`, `SEC_FSID`, `SEC_FEND`, `SEC_GCTL`, `SEC_GSTAT`, `SEC_RAISE`, `SEC_END`, `SEC_SCTL`, and `SEC_SSTAT`. These macros describe interrupt/fault/controller status, highest pending and active source IDs, priority/group masks, source configuration, source status, global error reporting, software interrupt raise, and interrupt end/acknowledge source IDs.
- TRU0 addresses and TRU fields: declares `REG_TRU0_SSR0` through `REG_TRU0_SSR86`, plus `REG_TRU0_MTR`, `REG_TRU0_ERRADDR`, `REG_TRU0_STAT`, `REG_TRU0_REVID`, and `REG_TRU0_GCTL`. Generic `TRU_*` field macros cover SSR lock/select, four packed master-trigger bytes, error address, address and lock-write status, revision major/minor IDs, global lock, MTR lock, soft reset, and non-MMIO enable.
- RCU0 addresses and RCU fields: declares reset-control registers from `REG_RCU0_CTL` through `REG_RCU0_SVECT1`. Field macros cover system reset and reset-out assert/deassert control, reset cause/status flags, boot mode, core reset control/status for cores 0 and 1, system interface disable/status, software vector locks, and boot-code storage.
- SPU0 addresses and SPU fields: declares `REG_SPU0_CTL`, `REG_SPU0_STAT`, and `REG_SPU0_WP0` through `REG_SPU0_WP85`. Generic fields expose write-protect-register lock, global lock disable/status, lock-write/address errors, and per-protected-resource write-protect enables for system masters 0/1 and core masters 0/1.
- CGU0 addresses and CGU fields: declares control, status, divisor, and clock-output select registers. Fields cover PLL multiplier and divide-frequency control, lock and wait-for-idle bits, PLL and divisor error/status flags, clock buffer status for CCLK/SCLK/DCLK/OUTCLK, clock divisor values, and `CLKOUTSEL`.
- DPM0 addresses and DPM fields: declares power-management control/status, core/system clock-buffer disable/enable/status/sticky registers, wake enable/polarity/status, hibernate disable, power-good counter, and 16 restore registers. Fields cover block enable/reset/wakeup behavior, wake source masks for RTC, USB, keypad, GPINT, CAN, MSI, CNT, LP and wake pins, core/system clock buffer state, hibernate enable/disable inputs, and retained restore values.
- EFS0 addresses and EFS fields: declares eFUSE control plus eight data registers. The visible field macro for `EFS_CTL` exposes the eFUSE-read enable bit; data-register field layout is not defined in this chunk.
- USB0 addresses: declares USB common, indexed endpoint, FIFO, device-control, FIFO sizing/addressing, endpoint/RAM/link information, multi-point hub/function, endpoint 0-11 host/peripheral CSR, DMA channel, request-packet-count, chirp/timeout, LPM, VBUS, battery charging, PHY, and PLL/oscillator addresses. Some logical host/peripheral and endpoint-zero aliases share identical addresses by design.
- USB generic fields through `USB_EP0_TYPE`: covers `USB_FADDR`, `USB_POWER`, endpoint interrupt status/enables, common interrupt status/enables, frame/index/test mode, indexed endpoint max packet and host/peripheral CSR fields, indexed endpoint counters/types/interval/config-data, `USB_DEV_CTL`, dynamic FIFO sizing/addressing/info fields, soft reset, multi-point hub/function fields, endpoint max-packet fields, endpoint 0 host/peripheral CSR fields, normal endpoint host/peripheral TX/RX CSR fields, RX counters, and endpoint 0 type speed. The later normal `USB_EP_TXTYPE` field block begins after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Optional `REG_*` macros assign fixed memory-mapped addresses to a peripheral instance.
2. A generic register block header names a register layout.
3. `BITP_*` macros give bit positions.
4. `BITM_*` macros give masks with explicit integer widths.
5. `ENUM_*` macros provide named values for Boolean or multi-bit fields.

Runtime sequencing is supplied by board support code, interrupt handlers, power/reset code, clock setup, USB drivers, and other low-level firmware that include this header and perform volatile MMIO reads/writes against these addresses.

## State And Data Effects

The macros themselves mutate no software state and allocate no data. They describe hardware state and command bits:

- SEC state includes interrupt controller enable/reset/idle state, NMI status, pending and active interrupt source IDs, priority and group masks, fault pending/active/end source IDs, source target/group/priority routing, interrupt/fault/source enables, and global/source error flags.
- TRU state includes trigger source routing for 87 slave-select registers, packed master trigger values, lock state, error address capture, and global enable/reset behavior.
- RCU state includes system reset requests, reset-out behavior, reset cause latches, boot mode, core reset state, system-interface disable state, software-vector locking, and boot-code register contents.
- SPU state includes global and per-resource write-protection policy for core and system masters, plus lock-write/address error latches.
- CGU state includes PLL multiplier/divider settings, clock divisors, clock output selection, clock buffer status, and error states around illegal divisor, DF/MSEL, PLL lock, locked writes, or bad addresses.
- DPM state includes wake source configuration, clock-buffer gating, sticky status, hibernate disable masks, power-good timing, and restore slots used across low-power transitions.
- EFS state exposes eFUSE read enable and data-register addresses for nonvolatile fuse contents.
- USB state is broad: device address, soft connect, high-speed negotiation/status, suspend/resume/reset signaling, endpoint interrupt status and masks, common USB events, selected endpoint index, test mode, endpoint FIFOs, host/peripheral endpoint CSRs, DMA channels, multi-point hub routing, dynamic FIFO sizing, OTG/device status, LPM status/control, VBUS and battery charging controls, PHY and PLL control, endpoint packet sizes, data toggles, stalls, timeouts, FIFO flushes, DMA request modes, request-packet counts, RX byte counts, and endpoint transfer type/speed values.

Because these are direct hardware definitions, incorrect consumers can cause real device side effects even though this header has no executable logic.

## Dependencies

- Depends on `_ADI_MSK` and fixed-width integer types such as `uint8_t`, `uint16_t`, and `uint32_t`, defined earlier or included before this generated register block.
- Depends on the wider `defBF608.h` include guard and generation conventions. This chunk alone is not a standalone header.
- Depends on BF608 memory-map semantics for the `0xFFCA*` and `0xFFCC*` peripheral regions. Address macros are only meaningful when used through the target's MMIO access rules and required access widths.
- Depends on neighboring chunks for full peripheral coverage: SEC0 source register addresses are mostly before this range, and later USB field definitions continue after this range.
- Depends on hardware manuals or driver code for register access type semantics that are not encoded here, such as read-only, write-only, write-one-to-clear, read-clear, self-clearing, reserved-bit preservation, and required sequencing.
- USB address aliases depend on consumers selecting the correct host/peripheral or endpoint-zero name for the current controller mode even when the numeric address is the same.

## Risks And Invariants

- Manual edits are high risk. A wrong address, mask, enum value, or integer width compiles normally but can program the wrong hardware register or field.
- The range starts inside `SEC_CCTL`; a merged report must not treat this chunk as the complete `SEC_CCTL` definition because `LOCK`, `NMIEN`, their masks, and their enums are in previous lines.
- The range ends before the `USB_EP_TXTYPE` bitfield block. The last complete USB block in this chunk is `USB_EP0_TYPE`.
- Register widths vary. USB uses many `uint8_t` and `uint16_t` masks, while SEC/TRU/RCU/SPU/CGU/DPM/EFS mostly use `uint32_t`; consumers should not assume every MMIO register is 32-bit.
- Many USB symbols intentionally alias the same address, especially endpoint 0 host/peripheral CSRs and generic endpoint CSR names. Deduplicating these names would lose mode-specific API clarity.
- Array-like register runs are generated but not always simple contiguous logical APIs. Examples include TRU SSR0-86, SPU WP0-85, USB MP0-11, USB EP0-11, DMA0-7, and DPM RESTORE0-15; consumers need the peripheral's stride and access-width rules, not only textual macro patterns.
- Lock bits in SEC, TRU, RCU, SPU, CGU, and DPM-related registers imply write-order and permission constraints. Writes after locking can raise lock-write errors or be ignored.
- Reset, clock, hibernate, and USB PHY/PLL controls are sequencing-sensitive. Incorrect ordering can reset cores, lose retained state, break clocks, or disconnect USB sessions.
- Status and clear semantics are not self-describing. Interrupt, error, FIFO, stall, timeout, and sticky-status fields require external documentation before read-modify-write or clear operations.

## Unresolved Cross-Chunk References

- Lines before 13733 contain the start of `SEC_CCTL` and the SEC0 instance address list, including the tail of `REG_SEC0_SSTAT*` and the `SEC_CCTL` `BITP_*`, `LOCK`, and `NMIEN` field definitions.
- Lines after 16642 contain `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, and the rest of the USB generic bitfield definitions, so this chunk cannot fully document normal endpoint transfer type and subsequent USB control fields.
- The file's include guard, `_ADI_MSK` definition, integer type includes, and any device-level comments are outside this line range.
- Actual consumers and access helpers are outside this chunk. Interrupt routing, reset sequencing, clock programming, power-management transitions, eFUSE reads, and USB endpoint/DMA operation must be resolved in board-support or driver source files.
- Register reset values, reserved-bit requirements, side-effect semantics, and legal multi-bit enum combinations are not completely represented by these macros and require BF608 hardware documentation or adjacent generated metadata.
