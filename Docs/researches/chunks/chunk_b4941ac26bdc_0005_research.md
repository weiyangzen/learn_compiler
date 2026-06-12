# Chunk Research: chunk_b4941ac26bdc_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 10947-13775

## Scope

This chunk is a generated-style Blackfin BF606 hardware definition slice. It is entirely C preprocessor data: memory-mapped register address macros, bit-position macros, bit-mask macros, and enumerated field-value macros for several on-chip peripherals. It contains no functions, structs, typedefs, executable statements, or include-guard boundaries.

The range starts in the middle of the ACM0 register-address list at `REG_ACM0_EVCTL6` and finishes in the middle of the USB `POWER` bitfield definitions at `ENUM_USB_POWER_NO_SUSPEND`. Major peripheral areas visible in this chunk are:

- ACM/ADC Control Module event, status, mask, order, and timing fields.
- DDR/DMC0 controller addresses and DMC timing, mode, PHY, pad, low-power, and status fields.
- SCB0-SCB11 system crossbar arbitration and interface-count registers.
- L2CTL0 L2 memory controller addresses and L2 ECC/access/error/priority fields.
- SEC0 System Event Controller addresses for SCI, SFI, global, and SSI register banks, plus SEC control/status/source/fault masks.
- TRU0 trigger-routing addresses and TRU slave-select, master-trigger, error, revision, and global-control fields.
- RCU0 reset-control addresses and reset/status/vector/core-reset fields.
- SPU0 secure-protection-unit addresses and SPU secure/peripheral/global fields.
- CGU0 clock-generation addresses and CGU PLL/divisor/status/CLKOUT fields.
- DPM0 dynamic-power-management addresses and DPM mode, wake, buffer, hibernate, and status fields.
- EFS0 eFUSE controller addresses and the single visible `EFS_CTL_READ` field.
- USB0 controller register addresses and the opening USB function-address and power-control bitfields.

## APIs And Data Defined

The public API exposed by this range is the macro namespace consumed by low-level BF606 runtime, startup, board-support, and driver code:

- `REG_<PERIPHERAL>...` constants map symbolic register names to absolute MMIO addresses. This chunk has 1,034 visible register-address macros. Examples include `REG_DMC0_CTL 0xFFC80004`, `REG_SEC0_GCTL 0xFFCA4000`, `REG_TRU0_MTR 0xFFCA57E0`, `REG_CGU0_CTL 0xFFCA8000`, and `REG_USB0_POWER 0xFFCC1001`.
- `BITP_<REGISTER>_<FIELD>` constants define field shift positions. This chunk has 497 visible position macros.
- `BITM_<REGISTER>_<FIELD>` constants define typed masks using `_ADI_MSK(mask,type)`. This chunk has 496 visible mask macros.
- `ENUM_<REGISTER>_<VALUE>` constants define pre-shifted field encodings for discrete options. This chunk has 158 visible enum-style macros.

Important visible register families and shapes:

- ACM0 register addresses continue the event-control/time/order arrays (`EVCTL6`-`EVCTL15`, `EVTIME0`-`EVTIME15`, `EVORD0`-`EVORD15`) plus `TMR0` and `TMR1`. Shared ACM bitfield templates cover `CTL`, timing control, current/event/missed-event status, masks, event control, and event order.
- DMC0 addresses cover core DDR controller control/status/configuration, timing registers `TR0`-`TR2`, mode-register shadows, DLL/PHY controls, and pad control. DMC field macros include initialization, self-refresh/power-down/deep-power-down, refresh/timing parameters, address/SDRAM sizing, CAS latency, burst length, termination, ODT, and pad-drive settings.
- SCB instance macros define arbitration read/write registers and slave/master interface counts for twelve crossbar instances. SCB0, SCB10, and SCB11 have multiple arbitration slots; SCB1-SCB9 expose slot 0 plus count registers.
- L2CTL0 address macros cover control, per-core/system access-control, status, priority counts, refresh address, ECC error-address slots, and error-type/address pairs. L2CTL masks expose lock bits, ECC mapping/disable/status by bank, write-disable by requester, refresh status, priority counters, and error causes.
- SEC0 provides the densest contiguous address block in this chunk. It includes two SCI register sets, SFI fault-management registers, global registers, and 140 source-interface `SCTLn`/`SSTATn` entries with an 8-byte stride. SEC field macros include lock/reset/enable, priority/group/core-target routing, interrupt/fault/source enables, pending/active/error status, source IDs, fault source/end IDs, and global error reporting.
- TRU0 defines 87 slave-select registers with 4-byte stride, then master-trigger, error-address, status, revision, and global-control registers. TRU masks describe slave selection, packed master-trigger bytes, lock-write/address errors, version fields, soft reset, and non-MMR enable.
- RCU0 defines reset-control/status, core-reset control/status, system-interface disable/status, software-vector lock, boot code, and software vectors. RCU masks describe lock, system reset, reset-out controls, boot mode, reset causes, core 0/1 reset wake/wait, system-interface disable/status, vector lock, boot code, and software vector fields.
- SPU0 defines secure/peripheral ID, secure-protection, secure-locked, write-protect, and global lock/control/status addresses. SPU masks expose lock, secure MMR mode, secure/non-secure protection states, privilege writes, global enable, and error/status reporting.
- CGU0 and DPM0 define clock and power control registers. CGU fields cover PLL multiplier, divide frequency, PLL/clock status, divisor update/alignment and output clock selection. DPM fields cover mode requests and statuses, PLL bypass/disable, hibernate/deep-sleep, clock-buffer enable/disable/status, wake-source enable/polarity/status, hibernate disable, and power-good count.
- USB0 address macros cover core USB controller registers, indexed endpoint 0 aliases, FIFO aliases for byte/halfword/word access, multipoint address/hub/port registers for endpoints 0-11, endpoint TX/RX CSR/MAXP/type/interval/count groups, USB DMA channel registers, request-packet counters, LPM/VBUS/battery/PHY/PLL registers. The chunk then starts USB bitfields for `USB_FADDR` and `USB_POWER`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time symbols that later code uses for MMIO reads, MMIO writes, register initialization tables, interrupt setup, clock/power sequencing, reset handling, and peripheral drivers.

The typical consuming flow is:

1. C or assembly code includes `defBF606.h`.
2. Code selects a register address macro such as `REG_CGU0_DIV`, `REG_SEC0_SCTL42`, or `REG_USB0_EP3_TXCSR_P`.
3. Code builds register values by ORing `BITM_*` masks and `ENUM_*` values, often using `BITP_*` shifts for variable-width fields.
4. The value is written to, or read from, the absolute MMIO address through volatile pointer access or low-level helper macros outside this chunk.
5. Hardware state changes according to the register semantics, not according to any logic in this header.

Several state-machine flows are implied by field names: DMC initialization waits on memory-init/DLL-calibration/idle status, SEC source configuration controls pending/active interrupt routing, CGU divisor updates interact with PLL lock/status, DPM mode requests affect current/previous mode status, and USB power bits drive reset/resume/suspend/high-speed negotiation. Those flows are only visible as register contracts here; implementation code is outside the chunk.

## State And Data Effects

This chunk does not allocate or mutate software state. Its constants describe hardware state that consumers may mutate:

- ACM state: event enables, event/missed-event write-one-to-clear status, event/missed-event interrupt masks, event ordering, timer completion, ADC timing, and busy/current-event status.
- DMC state: DDR controller initialization, low-power/self-refresh/deep-powerdown requests and acknowledgements, timing tables, SDRAM geometry, mode-register shadows, DLL/PHY calibration, ODT, and pad-drive/power settings.
- SCB state: crossbar read/write arbitration slots and the visible counts of master/slave interfaces.
- L2CTL state: L2 memory ECC enable/mapping/status, access write protection by core/system requester, error capture, priority counters, and refresh address.
- SEC state: global enable/reset/lock, source interrupt/fault enables, source pending/active/error status, SCI priority/group masking, SFI fault capture and end handling.
- TRU state: trigger source-to-slave routing, master-trigger byte fields, soft reset, enable, and address/lock error flags.
- RCU state: system/core reset controls, reset cause/status, system-interface disable, boot mode/code, and software-vector locks/values.
- SPU state: peripheral security policy, secure/protected/locked/write-protect bits, and global SPU error reporting.
- CGU/DPM state: PLL and clock divisors, clock output selection, PLL lock/bypass/enable status, core/system clock-buffer gating, wake-source handling, hibernate/deep-sleep controls, and power-good count.
- EFS state: eFUSE read initiation.
- USB state: USB function address, device power/reset/resume/suspend/high-speed flags, endpoint FIFOs/CSRs, endpoint host/peripheral aliases, USB DMA, LPM, VBUS, battery-charge, PHY, and PLL/oscillator controls.

Because many macros target reset, security, clock, memory-controller, and interrupt-controller hardware, a bad address or mask can alter boot viability, interrupt delivery, clocking, power transitions, memory reliability, or access control.

## Dependencies

- All `BITM_*` and `ENUM_*` macros in this chunk depend on `_ADI_MSK(mask,type)`, defined near the top of `defBF606.h` outside this range. `_ADI_MSK` preserves raw constants for assembler mode and casts to the requested integer type for C/C++ mode.
- The type names passed to `_ADI_MSK` (`uint8_t`, `uint16_t`, and `uint32_t`) must already be available through earlier header context or compiler environment.
- Consumers must treat `REG_*` constants as absolute MMIO addresses for BF606. This chunk does not provide accessors, volatile casts, memory barriers, endianness handling, or privilege checks.
- Instance-specific macros depend on naming conventions established across the full header: address macros are prefixed by concrete instances such as `DMC0`, `SEC0`, or `USB0`, while bitfield templates usually omit the instance suffix (`DMC_*`, `SEC_*`, `USB_*`) and apply to the matching register shape.
- Hardware semantics, reset values, access widths, and read/write side effects are not fully represented by the macros. They depend on the BF606 hardware reference and on driver code outside this chunk.
- Neighbor chunks provide earlier and later peripheral definitions that make the header complete. This slice is not standalone.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single changed `REG_*` address or `BITM_*` mask can silently redirect MMIO to the wrong register or field.
- Access width matters. USB register addresses include byte, halfword, and word-addressed aliases, and masks use `uint8_t` for the visible `USB_FADDR` and `USB_POWER` fields. Treating all addresses as 32-bit registers could be wrong for parts of the USB block.
- Aliased addresses are intentional in several USB groups. Endpoint 0 host/peripheral CSR names, TX/RX CSR aliases, FIFO byte/halfword/word aliases, and type/NAK/interval aliases share addresses by design. Duplicate-address checks must account for register aliasing.
- Large indexed arrays have regular strides that should remain intact: SEC `SCTLn`/`SSTATn` use 8-byte source slots, TRU `SSRn` uses 4-byte slots, USB endpoint registers use 0x10-byte endpoint spacing, USB MP registers use 8-byte endpoint spacing, and USB DMA channel registers use 0x10-byte channel spacing.
- Lock bits are common in SEC, TRU, RCU, SPU, CGU, and DPM. Consumers need correct unlock/write sequencing; the header only supplies the lock bit definitions.
- Write-one-to-clear and sticky status semantics are visible in comments for ACM event/missed-event status and implied in status blocks, but the macros themselves cannot enforce correct clearing behavior.
- DMC, CGU, DPM, RCU, and SEC registers can affect memory controller setup, clocks, power state, reset state, and interrupt routing. Incorrect use during startup can make failure modes hard to debug.
- Security-related SPU and SEC macros can alter fault routing and protected/secure access policy. Incorrect values may either block legitimate access or weaken intended isolation.
- The chunk begins and ends mid-peripheral-definition. Local validation should not assume this line range contains complete ACM or USB definitions.

## Unresolved Cross-Chunk References

- Lines before 10947 contain the start of `defBF606.h`, include guards, `_ADI_MSK`, required integer-type context, many earlier core/peripheral macros, and the earlier ACM0 address list from `REG_ACM0_CTL` through `REG_ACM0_EVCTL5`.
- Lines after 13775 contain the remainder of the USB `POWER` field macros and the rest of the USB register field definitions. This chunk ends before `BITM_USB_POWER_SUSEN` and related `SUSPEND`/`SUSEN` enum values are complete.
- The full set of USB register semantics cannot be reconstructed from this chunk because only `USB_FADDR` and part of `USB_POWER` bitfields are visible; endpoint, DMA, LPM, VBUS, PHY, and PLL field masks continue later.
- Actual MMIO accessor macros/functions, startup code, linker memory layout, interrupt vector mapping, and board-specific initialization are outside this chunk.
- The generated source or vendor register database used to produce these constants is not visible here, so address gaps, aliases, and reserved values cannot be independently validated from this chunk alone.
