# Research: sources/bpf-next/drivers/net/can/rockchip/Kconfig

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/Kconfig`
Purpose: Kconfig entry enabling the Rockchip CAN-FD driver.

Important symbols/configuration:
- `CONFIG_CAN_ROCKCHIP_CANFD` is tristate.
- Depends on `OF` and `ARCH_ROCKCHIP || COMPILE_TEST`.
- Selects `CAN_RX_OFFLOAD`, matching the implementation’s manual RX offload path.

Dependencies:
- Device-tree based systems only.
- Build-time dependency on CAN RX offload infrastructure.

Integration role:
- Gates compilation of the Rockchip multi-object driver.

Risks:
- No explicit dependency on runtime PM or clocks because those are generic kernel services, but the driver assumes them at runtime.

Study notes:
- The `select CAN_RX_OFFLOAD` line is the key hint for how RX is structured in code.
