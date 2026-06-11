# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/sysfs.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/sysfs.c`
- Purpose: exposes manual interference-mitigation mode and short-preamble toggles via sysfs.
- Important symbols: parsers `get_integer()` / `get_boolean()`, `DEVICE_ATTR(interference, ...)`, `DEVICE_ATTR(shortpreamble, ...)`, and register/unregister helpers.
- Dependencies/integration: uses driver mutex plus IRQ spinlock, calls `b43legacy_radio_set_interference_mitigation()`, and mutates `wldev->short_preamble`; registration is only valid at `B43legacy_STAT_INITIALIZED`.
- Risks: sysfs writes directly alter live radio behavior; capability checks gate use, but string parsing is permissive and there is no richer validation beyond mode mapping.
- Study notes: this is one of the few explicit user-facing control surfaces in the legacy driver subset.
