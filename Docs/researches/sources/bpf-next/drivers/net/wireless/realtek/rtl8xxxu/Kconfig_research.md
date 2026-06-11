# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/Kconfig

Source group: `group-002856-8da5ca76978b`
Grouped report: `Docs/researches/groups/group-002856-8da5ca76978b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/Kconfig`
Purpose: exposes the `RTL8XXXU` driver and optional untested-device matching to the kernel configuration system.

Important symbols/configuration:
- `config RTL8XXXU`
  - `tristate`: driver may be built-in, module, or omitted.
  - `depends on MAC80211 && USB`
  - `depends on LEDS_CLASS`
  - Help text positions it as a mac80211-based alternative to vendor drivers and lists supported chip families, including RTL8723BU.
- `config RTL8XXXU_UNTESTED`
  - `bool`
  - depends on `RTL8XXXU`
  - enables detection for unverified Realtek USB device IDs.

Dependencies:
- Build-time dependency on `MAC80211`, `USB`, and LED class support.
- `RTL8XXXU_UNTESTED` is purely subordinate to the main driver symbol.

Integration role:
- Controls whether the `rtl8xxxu` object in the Makefile is built and whether additional device detection paths are enabled.
- The help text sets user expectations: limited feature set, coexistence with `rtlwifi`, and module name `rtl8xxxu`.

Risks:
- Help text says the driver lacks 40 MHz channels and power management; if code evolves without updating Kconfig help, user-visible capability documentation may drift.
- `LEDS_CLASS` is mandatory, so deployments without LED support cannot enable the driver even if the core WLAN path would otherwise work.

Study notes:
- Use this file to understand feature gating and supported-build prerequisites before reading the implementation.
- Compare help-text claims against the fileops/capability flags in chip files if researching feature mismatches.
