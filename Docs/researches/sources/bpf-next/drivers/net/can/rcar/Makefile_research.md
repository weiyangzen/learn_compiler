# Research: sources/bpf-next/drivers/net/can/rcar/Makefile

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/rcar/Makefile`
Purpose: build rules for Renesas CAN drivers. It maps `CONFIG_CAN_RCAR` to `rcar_can.o` and `CONFIG_CAN_RCAR_CANFD` to `rcar_canfd.o`. Integration role: confirms there are separate classic and FD implementations, but no code is shown here. Study note: no further source-level conclusions are justified from this file alone.
