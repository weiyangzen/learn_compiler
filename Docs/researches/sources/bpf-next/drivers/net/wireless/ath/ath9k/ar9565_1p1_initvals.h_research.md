# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9565_1p1_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9565_1p1_initvals.h`
- Purpose: minimal delta header for AR9565 1.1; it mostly aliases all 1.0 tables and overrides only the radio postamble.
- Important symbols: nearly every exported name is `#define`-aliased to the 1.0 equivalent (`mac_core`, `baseband_core`, `soc_*`, RX gain, TX gain families, fast clock, PCIe PHY table). The only native data object is `ar9565_1p1_radio_postamble`.
- Dependencies: hard dependency on `ar9565_1p0_initvals.h`; correctness assumes all unchanged 1.0 tables remain valid for 1.1 silicon.
- Integration role: keeps chip-revision support compact by expressing 1.1 as “1.0 plus a small RF fixup,” which likely simplifies ath9k revision dispatch.
- Risks: alias-heavy design hides actual revision differences; if later changes update 1.0 tables, 1.1 inherits them automatically, which may or may not be desirable; the sole override touches RF postamble values, so subtle band-specific regressions are possible.
- Study notes: the only visible silicon delta is `0x000160ac` in `2G_*` columns of `radio_postamble`, suggesting a targeted 2.4 GHz analog adjustment rather than broad retuning.
