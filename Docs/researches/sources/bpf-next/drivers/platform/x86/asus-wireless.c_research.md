# Research: sources/bpf-next/drivers/platform/x86/asus-wireless.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-wireless.c`
- Purpose: small ACPI platform driver for ASUS wireless radio control hotkeys plus an airplane-mode LED tied to the `HSWC` ACPI method.
- Important symbols/config:
  - `struct hswc_params` abstracts per-device method arguments for `ATK4001` vs `ATK4002`.
  - `asus_wireless_method()` is the single ACPI call wrapper for `HSWC`.
  - `led_state_get/set/update` expose the radio LED as `asus-wireless::airplane`.
- Dependencies/integration:
  - Uses ACPI device IDs, input subsystem, LED class, platform bus, and a dedicated single-threaded workqueue.
  - ACPI notify `0x88` is translated into a `KEY_RFKILL` press/release pair.
- Integration role:
  - Complements larger ASUS laptop support by handling firmware that exposes radio control through separate ACPI nodes instead of the generic WMI path.
- Risks:
  - LED updates are asynchronous and fire-and-forget; ACPI method failures are logged but not surfaced to LED callers.
  - Remove path explicitly unregisters a devm-registered LED; this is deliberate cleanup but worth checking against current LED/devm expectations.
- Study notes:
  - Very linear driver: probe allocates input + LED + notify handler, notify emits key, LED methods call `HSWC`.
