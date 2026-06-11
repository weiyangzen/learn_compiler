# Research: sources/bpf-next/include/linux/pinctrl/pinctrl.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pinctrl/pinctrl.h`
Primary public pinctrl API and type surface for controller drivers. It defines group/pin/function descriptors (`pingroup`, `pinctrl_pin_desc`, `pinfunction`), GPIO range plumbing, controller vtables (`pinctrl_ops`), controller registration descriptor (`pinctrl_desc`), and lifecycle helpers such as `pinctrl_register_and_init()`, `pinctrl_enable()`, and GPIO range lookup helpers. Dependencies include `pinmux_ops`, `pinconf_ops`, DT support, and module ownership; study risks are config-gated fields under `CONFIG_GENERIC_PINCONF`, deprecated-but-still-exported registration helpers, and the requirement that group/function naming stays consistent across ops tables.
