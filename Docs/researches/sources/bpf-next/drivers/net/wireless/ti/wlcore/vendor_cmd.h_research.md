# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/vendor_cmd.h

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/vendor_cmd.h`
- Purpose: shared definitions for TI vendor command IDs, attribute IDs, event IDs, and the registration hook.
- Important symbols/configuration:
  - `TI_OUI` set to `0x080028`.
  - `enum wlcore_vendor_commands` defines SmartConfig start/stop/set-group-key subcommands.
  - `enum wlcore_vendor_attributes` defines payload keys including `FREQ`, `PSK`, `SSID`, `GROUP_ID`, `GROUP_KEY`.
  - `enum wlcore_vendor_events` defines SmartConfig sync/decode notifications.
  - `wlcore_set_vendor_commands()` declaration under `__KERNEL__`.
- Dependencies:
  - Consumed by `vendor_cmd.c`; relies on cfg80211/nl80211 vendor-command framework types in kernel builds.
- Integration role:
  - Establishes the numeric userspace ABI for TI vendor extensions in this driver.
- Risks:
  - ABI stability matters: renumbering enums or changing `TI_OUI` would break userspace tooling.
  - Some declared attributes (`PSK`, `SSID`, `FREQ`) are not used by the visible handlers, so the enum is broader than the current implementation.
- Study notes:
  - Compare this header with the policy and handler logic in `vendor_cmd.c` to see which parts of the declared ABI subset are actually wired up here.
