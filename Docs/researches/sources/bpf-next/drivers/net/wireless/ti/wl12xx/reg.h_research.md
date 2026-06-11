# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/reg.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/reg.h`
- Purpose: wl12xx register map and boot/PLL/top-register constants for the wlcore-backed generation.
- Important symbols/config: defines partition-visible register addresses, interrupt registers, OCP/top-register access protocol, ELP/DRPW/PLL control registers, clock-detection bits, chip fuse/PG version accessors, and boot constants such as `WL12XX_EEPROMLESS_IND`.
- Dependencies/integration: consumed primarily by `wl12xx/main.c` boot/setup logic and indirectly by wlcore register access via the `rtable`.
- Risks/study notes: like wl1251 `reg.h`, this mixes physical addresses and semantic bitfields; the OCP/top-register access protocol (`OCP_CMD_*`, ready/status bits) is especially important because boot code depends on polling these correctly.
