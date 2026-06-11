# Research: sources/bpf-next/drivers/net/ethernet/realtek/Makefile

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/Makefile`
- Purpose: build mapping for Realtek Ethernet drivers.
- Important symbols/config: `8139cp.o`, `8139too.o`, composite `r8169.o` built from `r8169_main.o r8169_firmware.o r8169_phy_config.o` plus optional `r8169_leds.o`, and subdirectory build for `rtase/`.
- Dependencies/integration: directly mirrors Kconfig symbols `CONFIG_8139CP`, `CONFIG_8139TOO`, `CONFIG_R8169`, `CONFIG_R8169_LEDS`, `CONFIG_RTASE`.
- Risks/study notes: `r8169` is multi-object, so headers like `r8169.h` and helpers like `r8169_firmware.c` / `r8169_leds.c` are internal implementation units, not standalone drivers.
