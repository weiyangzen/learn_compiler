# Research: sources/bpf-next/drivers/net/ethernet/realtek/r8169_leds.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_leds.c`
- Purpose: optional LED class-device integration for `r8169` family NIC LEDs, exposing hardware netdev-trigger control.
- Important symbols: `struct r8169_led_classdev` wraps `led_classdev` plus netdevice/index; separate control paths exist for RTL8168 (`rtl8168_*`) and RTL8125 (`rtl8125_*`). `r8169_trigger_mode_is_valid()` rejects half/full-duplex trigger combinations and requires RX/TX activity to be paired.
- Dependencies/integration: depends on LED core, `TRIGGER_NETDEV_*` flags, and hardware accessors declared in `r8169.h` but implemented elsewhere. `rtl8168_init_leds()` / `rtl8125_init_leds()` allocate arrays of LED devices; `r8169_remove_leds()` unregisters them.
- Risks: registration errors are intentionally ignored, so LED support is best-effort. For RTL8168, unsupported “Option2” mode is forcibly cleared when read back.
- Study notes: each LED is named through `r8169_get_led_name()`, is retained at shutdown, and advertises `hw_control_trigger = "netdev"` so userspace can bind standard netdev LED semantics directly to NIC hardware.
