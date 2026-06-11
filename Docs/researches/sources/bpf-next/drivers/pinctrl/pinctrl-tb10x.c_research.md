# Research: sources/bpf-next/drivers/pinctrl/pinctrl-tb10x.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-tb10x.c`
- Pinmux-focused driver for Abilis TB10x, with a large static pin inventory and static pin-group definitions describing which pins share a port/mode and whether that mode is “GPIO-only”.
- The central model is `struct tb10x_pinfuncgrp` plus runtime `struct tb10x_pinctrl`: ports 0..8 map onto 2-bit mode fields in one hardware register, `ports[]` tracks the current mode and a reference count, and `gpios` is a bitmap used to block muxing conflicts.
- DT mapping is simple: each child node names an `abilis,function`, and `tb10x_dt_node_to_map()` creates one mux map binding that function to the child node name as the group selector.
- Mux/GPIO arbitration is the interesting part: `tb10x_gpio_request_enable()` scans all groups to find the port/mode required for GPIO use and rejects pins already occupied by an active mux mode, while `tb10x_pctl_set_mux()` rejects ports locked to a different mode or pins currently reserved as GPIO.
- There is no pinconf or gpiochip here; this driver’s role is to keep the port mode register coherent for consumers elsewhere in the system.
- Risks/study notes: mux state accounting only increments `ports[port].count` and there is no visible symmetric decrement for released mux functions, so mode locks appear monotonic; `set_mux()` keys behavior off `group_selector` only, so the DT/function naming contract matters more than function selector semantics.
