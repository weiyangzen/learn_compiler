# Research: sources/bpf-next/drivers/net/wireless/intersil/Kconfig

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/Kconfig`
Purpose: top-level Kconfig menu for Intersil wireless drivers. Important symbols/config: `WLAN_VENDOR_INTERSIL` defaults `y` and conditionally sources `drivers/net/wireless/intersil/p54/Kconfig`. Integration role: purely menu plumbing for the vendor subtree. Risks/study notes: no code, but default-`y` means the vendor menu is usually visible.
