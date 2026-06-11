# Research: sources/bpf-next/drivers/net/wireless/broadcom/Kconfig

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/Kconfig`
- **Purpose:** Top-level Kconfig gate for Broadcom wireless drivers.
- **Important symbols/config:** `WLAN_VENDOR_BROADCOM` is a menu boolean defaulting to `y`.
- **Integration role:** If enabled, it includes three subordinate menus: `b43`, `b43legacy`, and `brcm80211`.
- **Dependencies:** Pure Kconfig composition; no code dependencies.
- **Risks:** None in code terms; disabling this only hides suboptions from configuration, as the help text explicitly states.
- **Study notes:** This is the menu root for the Broadcom subset, not a build rule itself.
