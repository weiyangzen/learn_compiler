# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.h

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb.h`
- Purpose: RTL8366RB-specific shared header for constants, LED register layout, optional LED data structures, and the chip-private runtime struct.
- Important symbols/configuration: port/PHY/LED-group counts, LED register/mask macros, `enum rtl8366_ledgroup_mode`, `struct rtl8366rb_led`, `struct rtl8366rb` with per-port MTU cache and PVID state, and prototype for `rb8366rb_set_ledgroup_mode()`.
- Dependencies: `realtek.h`, LED subsystem types behind `CONFIG_NET_DSA_REALTEK_RTL8366RB_LEDS`, and the core driver/LED helper source files that consume these declarations.
- Integration role: centralizes RTL8366RB-specific ABI between `rtl8366rb.c` and `rtl8366rb-leds.c`, especially around shared LED-group semantics and chip-private storage sizing.
- Risks: compile-time stubs hide LED functionality entirely when the LED option is off, so behavior depends materially on Kconfig; comments note LED manual-control registers are ignored unless the corresponding group is in `FORCE` mode.
- Study notes: this header explains why LED control is group-oriented rather than individual and why `struct rtl8366rb` needs both MTU and PVID software shadow state.
