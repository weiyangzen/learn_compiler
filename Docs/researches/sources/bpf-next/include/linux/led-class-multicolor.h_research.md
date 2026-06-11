# Research: sources/bpf-next/include/linux/led-class-multicolor.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/led-class-multicolor.h`
Adds multicolor LED support via `struct mc_subled` and `struct led_classdev_mc`, plus registration APIs and `led_mc_calc_color_components()`. It depends on the generic LED class and DT color bindings.

Its role is to represent one logical LED composed of multiple color channels while reusing LED core naming/registration. Study note: per-channel intensity bookkeeping lives in `subled_info`; callers must keep `num_colors` consistent with allocated channel data.
