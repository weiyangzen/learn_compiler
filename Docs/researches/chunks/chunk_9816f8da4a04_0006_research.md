# Chunk Research: chunk_9816f8da4a04_0006

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 13733-16642

## Scope

This chunk is a generated-style Blackfin BF609 hardware register header fragment. It contains C preprocessor definitions only: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and enumerated field values (`ENUM_*`). There are no functions, structs, runtime branches, or storage definitions in this range.

The chunk begins in the middle of the System Event Controller `SEC_CCTL` field definitions, continues through SEC field definitions, then defines address and field macro surfaces for TRU, RCU, SPU, CGU, DPM, EFS, and USB0. It ends after the `USB_EP0_TYPE` field definitions, immediately before `USB_EP_TXTYPE`.

## APIs And Macro Surface

The exposed API is the macro namespace consumed by BF609 low-level firmware, board support, libgloss startup code, and any C code that performs memory-mapped register access against this header.

SEC macros cover the tail of `SEC_CCTL` and then complete control/status field definitions for:

- Core interrupt status and selection: `SEC_CSTAT`, `SEC_CPND`, `SEC_CACT`, `SEC_CPMSK`, `SEC_CGMSK`, `SEC_CPLVL`, and `SEC_CSID`.
- Fault handling: `SEC_FCTL`, `SEC_FSTAT`, `SEC_FSID`, and `SEC_FEND`.
- Global and source handling: `SEC_GCTL`, `SEC_GSTAT`, `SEC_RAISE`, `SEC_END`, `SEC_SCTL`, and `SEC_SSTAT`.

The TRU0 block defines `REG_TRU0_SSR0` through `REG_TRU0_SSR86`, plus `REG_TRU0_MTR`, `REG_TRU0_ERRADDR`, `REG_TRU0_STAT`, `REG_TRU0_REVID`, and `REG_TRU0_GCTL`. Generic TRU fields describe slave select locking and values, master trigger bytes, error address, address/lock-write status, revision fields, and global enable/reset/lock controls.

The RCU0 block defines reset-control addresses for control/status, core reset control/status, system-interface disable/status, software vector lock, boot code, and software vectors. Generic RCU fields cover system reset and reset-out control, reset-source status, core reset bits for core 0/1, system-interface disable/status, software vector lock, and boot code fields.

The SPU0 block defines `REG_SPU0_CTL`, `REG_SPU0_STAT`, and `REG_SPU0_WP0` through `REG_SPU0_WP85`. Generic SPU fields cover write-protect register lock, global lock disable/status, lock-write/address error status, and per-master write-protect enable bits for system masters and core masters.

The CGU0 block defines clock generator control, status, divisor, and clock-output-select addresses. Generic CGU fields expose PLL and clock configuration state: lock/wait-for-idle, multiplier/divide-frequency control, PLL lock/bypass/enable status, divisor write/configuration errors, buffer status bits, clock alignment, divisors for OUTCLK/DCLK/SCLK/SYSCLK/CCLK, and CLKOUT source selection.

The DPM0 block defines dynamic power-management addresses for control/status, core/system clock-buffer enable/disable/status, wake enable/polarity/status, hibernate disable, power-good counter, and save/restore register slots. Generic DPM fields cover hibernate/deep-sleep/PLL state transitions, current/previous mode status, clock-buffer gating, wake source configuration, hibernate disable bits, and power-good count.

The EFS0 block defines eFUSE control and data register addresses (`REG_EFS0_CTL`, `REG_EFS0_DAT0` through `REG_EFS0_DAT7`) and the generic `EFS_CTL_READ` bit.

The USB0 address block is large and includes:

- Core USB registers for function address, power, TX/RX interrupts and enables, common IRQ/IEN, frame, index, test mode, device control, FIFO sizing/addressing, endpoint/RAM/link info, soft reset, VBUS, battery charging, PHY, PLL/oscillator, LPM, chirp/timeouts, DMA, and request-packet counts.
- Indexed endpoint aliases near `0xFFCC1010` using `EPI_*` and `EP0I_*` names.
- FIFO aliases for byte, half-word, and word access across endpoints 0-11.
- Multipoint TX/RX function/hub/port registers for endpoints 0-11.
- Direct endpoint register families for TX/RX maximum packet size, host/peripheral TX/RX CSR, byte counts, types, intervals, and EP0 aliases.

Generic USB field macros in this chunk cover `USB_FADDR`, `USB_POWER`, TX/RX interrupt status and enables, common USB IRQ/IEN, frame/index/test mode, indexed endpoint max-packet/CSR/count/type/config-data registers, device control, FIFO size/address registers, endpoint/RAM/link info, soft reset, multipoint address/hub/port fields, direct endpoint TX/RX max-packet registers, EP0 and endpoint TX/RX CSRs in host and peripheral modes, RX byte counts, and EP0 speed type. The next register family, `USB_EP_TXTYPE`, starts after the chunk.

## Control Flow

There is no executable control flow in this chunk. The implied runtime control flow lives in external users that combine these macros with volatile loads/stores or register accessor helpers.

The field names show likely hardware sequences:

- SEC users enable or reset controller paths, set priority/group/core-target routing, raise or end IRQs by source ID, poll pending/active/source-valid status, and inspect fault/error causes.
- TRU users program slave-select routes, lock SSR/MTR/global control fields, trigger masters through packed `MTR0`-`MTR3` bytes, and inspect lock-write/address errors.
- RCU users assert/deassert system or reset-out signals, reset individual cores, inspect reset sources, disable system interfaces, lock software vectors, and read/write boot-code/vector state.
- SPU users configure write protection for many protected resources and check global lock, lock-write error, and address error state.
- CGU/DPM users sequence PLL/divisor changes, wait for idle/alignment/lock, gate clock buffers, enter low-power modes, configure wake sources and polarity, and restore saved state.
- USB users configure device/host mode, high-speed negotiation, soft connect, suspend/resume/reset, interrupt masks, endpoint FIFOs, host versus peripheral endpoint CSR behavior, DMA channels, multipoint hub/function routing, LPM, VBUS, battery charging, and PHY/PLL controls.

Ordering constraints, clear-on-write behavior, required delays, volatile access width, interrupt acknowledgement, and polling loops are not encoded in these macros and must come from BF609 hardware documentation or the code that includes this header.

## State

This chunk models hardware state as constants rather than variables. Important state classes include:

- Interrupt and event-controller state: highest pending/active IRQ source and priority, priority/group masks, priority levels, source ID, fault active/pending/end state, global/source errors, core target, edge/level selection, source/fault/interrupt enablement, and source channel ID.
- Trigger routing state: per-slave route selection, route locks, master trigger values, global enable/reset/lock state, revision, and error address/status.
- Reset/protection state: reset source/status bits, reset-out control, core reset state, system interface disable/status, software-vector locks, boot code, SPU global/write-protect locks, and protected master masks.
- Clock and power state: PLL and divider settings/status, clock buffer enable/disable/status/sticky bits, low-power mode commands and current/previous modes, wake source enables/polarity/status, hibernate exclusions, and power-good timing.
- Persistent/one-time data state: EFS data register address surface and the eFUSE read trigger bit.
- USB controller state: function address, power and bus mode, endpoint interrupt pending/enabled bits, common USB interrupt pending/enabled bits, frame/index/test mode, endpoint max-packet sizes, host/peripheral endpoint CSR status/control bits, FIFO sizing/addressing, device control/session/VBUS host-device role, endpoint memory capabilities, soft reset bits, multipoint hub/function/port addressing, DMA channel registers, LPM and PHY/battery/PLL controls.

The macros use typed `_ADI_MSK(..., uint8_t|uint16_t|uint32_t)` expressions, so consumers must preserve the intended register width when reading and writing hardware.

## Dependencies

This fragment depends on definitions outside the chunk:

- The surrounding include guard, standard integer typedefs, and `_ADI_MSK` macro definition elsewhere in `defBF609.h` or included support headers.
- The missing beginning of `SEC_CCTL`, which defines its register header and earlier `LOCK`/`NMIEN`/`WFI` position and mask macros.
- C preprocessor consumers that know the naming convention: `REG_` for absolute addresses, `BITP_` for shift positions, `BITM_` for masks, and `ENUM_` for named field values.
- Architecture-specific memory-mapped I/O helpers or direct volatile pointer casts that turn absolute addresses such as `0xFFCA5000` and `0xFFCC1000` into accesses of the correct width.
- BF609 hardware semantics for access type, reset values, write-one-to-clear behavior, lock behavior, reserved bits, and legal programming order.

## Risks

- These constants compile even if a register address, width, mask, or enum value is wrong; failures would appear as incorrect hardware programming rather than compiler errors.
- The chunk mixes 8-bit, 16-bit, and 32-bit USB registers. Using the wrong access width can read or modify adjacent registers because many USB addresses are byte- or half-word-spaced.
- Several USB register names are aliases for the same address, especially EP0, indexed endpoint, host/peripheral CSR, and FIFO byte/half-word/word variants. Naive duplicate-address handling could incorrectly treat these as conflicts instead of intentional access-mode aliases.
- Many control fields are lock-protected (`LOCK`, `WPLCK`, `GLCK`, SSR/MTR/global locks). Code that writes after locking may set lock-write error status or silently fail depending on hardware semantics.
- Status and command fields are adjacent in several units. For example reset, interrupt, fault, FIFO flush, data toggle, stall, and endpoint packet-ready bits may have side effects on write that are not visible from the macro definitions alone.
- Numbered register runs are easy to misuse: TRU SSR has 0-86 entries, SPU WP has 0-85 entries, USB endpoint families generally use endpoints 0-11, and DPM wake/hibernate fields use 0-7. Off-by-one code generation would still compile.
- Clock, reset, DPM, and USB PHY/PLL fields are sequencing-sensitive. Incorrect ordering can hang the bus, lose interrupt routing, or enter low-power/reset states unexpectedly.
- The chunk starts and ends at register-family boundaries that are not semantically complete, so a merged report must stitch adjacent chunks before making whole-file claims.

## Unresolved Cross-Chunk References

- Lines before 13733 contain the start of `SEC_CCTL`, including the section header and earlier position/mask/enum definitions for lock, NMI enable, and WFI.
- Earlier lines also contain the SEC0 register address block, including `REG_SEC0_*` addresses that pair with the generic SEC field macros in this chunk.
- Lines after 16642 contain `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, `USB_EP_RXTYPE`, and likely the remaining USB field definitions for interval, config, DMA, LPM, VBUS, battery charging, PHY, and PLL/oscillator registers whose addresses are introduced in this chunk.
- Runtime users of these macros are outside this source range. Access width, volatile semantics, interrupt acknowledgement rules, and hardware sequencing must be resolved from surrounding libgloss code, BF609 support code, and the BF609 hardware reference.
