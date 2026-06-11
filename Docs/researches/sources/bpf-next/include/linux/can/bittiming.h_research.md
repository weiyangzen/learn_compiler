# Research: sources/bpf-next/include/linux/can/bittiming.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/bittiming.h`
Purpose: CAN/CAN FD/CAN XL bit timing, TDC, and PWM parameter definitions plus calculation/validation entry points. Important symbols are `struct can_tdc`, `can_tdc_const`, `can_pwm`, `can_pwm_const`, `data_bittiming_params`, inline helpers like `can_get_relative_tdco()` and `can_bit_time()`, and CONFIG-gated `can_calc_*` functions. Dependencies include netdevice, CAN netlink types, and math/time macros; integration role is shared timing policy used by CAN drivers and rtnetlink configuration. Risk/study notes: control-mode masks are subtle, TDC semantics change between auto/manual/disabled modes, and CONFIG stubs intentionally return user-visible extack errors.
