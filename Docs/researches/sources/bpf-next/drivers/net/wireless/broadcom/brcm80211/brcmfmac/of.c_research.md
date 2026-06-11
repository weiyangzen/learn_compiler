# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.c

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.c`
- Purpose: parses device-tree data into `brcmf_mp_device` settings: board identity, antenna SKU, calibration blob, country-code mapping, MAC address, SDIO drive strength, OOB IRQ, and optional LPO clock.
- Important symbols: `brcmf_of_get_country_codes()` parses `brcm,ccode-map` / `brcm,ccode-map-trivial`; `brcmf_of_probe()` handles generic DT properties plus SDIO-specific IRQ setup.
- Dependencies/integration: runs during device bring-up before firmware selection/init; depends on OF helpers, clock framework, and driver-side platform-data structs from `common.h`.
- Risks: many properties are treated as optional and failures are intentionally softened to keep probe moving; country-code parsing depends on exact `XX-YY-N` string formatting, and SDIO IRQ setup only happens when an interrupt is present and the bus type matches.
- Study notes: the function has two scopes mixed together: board metadata parsed for any matching device node, and legacy-compatible wireless-specific parsing gated by `brcm,bcm4329-fmac`.
