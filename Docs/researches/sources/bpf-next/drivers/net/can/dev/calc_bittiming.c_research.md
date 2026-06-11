# Research: sources/bpf-next/drivers/net/can/dev/calc_bittiming.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/calc_bittiming.c`
Bit-timing calculator for classical CAN, CAN FD, and CAN XL/TMS-derived PWM helpers. Important symbols are the recommended sample-point heuristics, `can_update_sample_point()`, `can_calc_bittiming()`, `can_calc_tdco()`, and `can_calc_pwm()`. Integration role is computational support for netlink/device setup: it turns bitrate requests into `prop_seg`/`phase_seg*`/`brp`/`sjw`, and can auto-derive TDC offset or PWM symbols when the controller supports those features. Study note: the algorithm minimizes bitrate error first and sample-point error second, with a hard 5% bitrate-error cap.
