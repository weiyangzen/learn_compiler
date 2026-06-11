# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/caps.c

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/caps.c`
- Purpose: translates EEPROM header bits and chip version into usable software capability flags and frequency ranges; also exposes a narrow PSPOLL capability hook.
- Important symbols: `ath5k_hw_set_capabilities()` fills `ah->ah_capabilities` with supported PHY modes, 2 GHz/5 GHz ranges, TX queue count, PHY error counter support, and MRR support. `ath5k_hw_enable_pspoll()` / `ath5k_hw_disable_pspoll()` only implement AR5210 behavior via `AR5K_STA_ID1` bits.
- Dependencies: consumes EEPROM fields already loaded into `cap_eeprom`, chip version/radio revision from `ath5k_hw`, and regulatory helper `ath_is_49ghz_allowed()` from `../regd.h`.
- Integration role: called during attach after EEPROM init; its outputs drive later band setup in `base.c` and determine runtime features like queue count and multi-rate retry.
- Risks: capability inference is partly heuristic and partly EEPROM-driven; the 2 GHz override path depends on `cap_needs_2GHz_ovr` being set elsewhere; PSPOLL helpers ignore `bssid` and `assoc_id` arguments and simply return `-EIO` on non-5210 devices.
- Study notes: this is the bridge between raw EEPROM policy and the band/rate tables later exposed to cfg80211/mac80211.
