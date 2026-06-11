# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Kconfig

Source group: `group-002798-d7c2f74acf5e`
Grouped report: `Docs/researches/groups/group-002798-d7c2f74acf5e_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Kconfig`
Purpose: kernel configuration for the iwlegacy family and its 3945/4965 variants.

Important symbols/configuration:
- Base symbol: `IWLEGACY` (`tristate`), selecting `FW_LOADER`, `LEDS_TRIGGERS`, `MAC80211_LEDS`.
- Device symbols: `IWL4965` and `IWL3945`, both `tristate`, both depending on `PCI && MAC80211` and LED support.
- Debug options under the submenu:
  - `IWLEGACY_DEBUG` enables extensive debug logging and the runtime `debug_level` sysfs control.
  - `IWLEGACY_DEBUGFS` enables low-impact debugfs exposure, gated by `MAC80211_DEBUGFS`.

Dependencies:
- Tied to kernel Kconfig infrastructure and mac80211/LED subsystems.
- Drives the `Makefile` object selection and conditional debugfs/debug code compilation.

Integration role:
- Controls whether the 4965 driver is built, as built-in or module.
- Gates optional observability paths that `4965-rs.c` and other files conditionally compile against.

Risks:
- `IWLEGACY_DEBUG` materially increases module size and logging volume.
- Debugfs features only exist when both iwlegacy and mac80211 debugfs support are enabled; runtime tooling must not assume presence.

Study notes:
- The help text documents the firmware dependency and expected module names (`iwl4965`, `iwl3945`).
- For this subset, `CONFIG_IWLEGACY_DEBUGFS` directly affects extra objects in `Makefile` and debugfs code paths in `4965-rs.c`.
