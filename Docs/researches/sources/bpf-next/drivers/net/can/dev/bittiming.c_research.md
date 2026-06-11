# Research: sources/bpf-next/drivers/net/can/dev/bittiming.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/bittiming.c`
Validation/fixup helpers for CAN bittiming and CAN XL PWM timing. Key routines are `can_sjw_set_default()`, `can_sjw_check()`, `can_get_bittiming()`, and `can_validate_pwm_bittiming()`, which either calculate from bitrate, fix up explicit timing values, or validate fixed-rate lists and PWM symbol geometry. It depends on `struct can_priv` clock settings, bitrate/timing constants, and extack for user-visible diagnostics; it is called from the netlink configuration path. Risk: `can_validate_bitrate()` formats the extack with `bt->brp` instead of `bt->bitrate`, which looks like a message bug rather than logic failure.
