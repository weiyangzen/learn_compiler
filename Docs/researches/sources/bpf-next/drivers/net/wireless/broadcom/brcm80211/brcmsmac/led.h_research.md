# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.h

Source group: `group-002788-416363a4b1b8`
Grouped report: `Docs/researches/groups/group-002788-416363a4b1b8_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/led.h`
Purpose: small feature-gated LED interface and state definition for brcmsmac.

Important symbols/configuration:
- `struct brcms_led`: stores class-device name buffer and owned `gpio_desc`.
- `CONFIG_BRCMSMAC_LEDS` conditional API: real declarations when enabled, inline no-op / `-ENOTSUPP` stubs otherwise.

Dependencies:
- Forward declaration of `struct gpio_desc`.
- Requires `struct brcms_info` from other headers for API signatures.

Integration role:
- Lets the rest of the driver call LED register/unregister unconditionally while compile-time configuration strips support cleanly.

Risks:
- Inline stubs return `-ENOTSUPP` for registration; callers must tolerate that as non-fatal if LED support is optional.
- Header does not include errno definitions itself, so it relies on indirect includes.

Study notes:
- This is intentionally minimal; all policy and subsystem interaction are in `led.c`.
