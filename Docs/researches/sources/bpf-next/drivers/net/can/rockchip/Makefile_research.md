# Research: sources/bpf-next/drivers/net/can/rockchip/Makefile

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/Makefile`
Purpose: Build composition for the Rockchip CAN-FD driver.

Important symbols/configuration:
- Produces `rockchip_canfd.o` from `-core`, `-ethtool`, `-rx`, `-timestamp`, and `-tx`.

Dependencies:
- Tied to `CONFIG_CAN_ROCKCHIP_CANFD`.

Integration role:
- Shows the driver is intentionally split by function: probe/core, RX path, TX path, timestamping, ethtool stats.

Risks:
- Cross-file invariants are important; shared state lives in `rockchip_canfd.h`.

Study notes:
- Use this file as the roadmap for reading order after the header.
