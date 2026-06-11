# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.c

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.c`
- Purpose: holds static rate metadata and rate-set manipulation logic, including default supported rates, MCS tables, RX ratespec computation, and hardware filtering.
- Key symbols: `rate_info[]` maps legacy rates to PHY properties; `mcs_table[]` maps MCS index to 20/40 MHz and SGI bitrates plus PHY control byte; static `legacy_phycfg_table`; exported default ratesets such as `cck_ofdm_mimo_rates`, `ofdm_rates`, `cck_rates`.
- Dependencies/integration: depends on `d11.h`, `pub.h`, `rate.h`, and utilities like `setbit/clrbit`; feeds capability negotiation and TX/RX control generation across the driver.
- Risks/study notes: many tables are positional and firmware/PHY-specific; `brcms_c_rateset_mcs_upd()` only clears `mcs[i]` for byte indices `i >= txstreams`, which is easy to misread as stream-level filtering rather than per-byte bitmap truncation; `brcms_c_compute_rspec()` silently falls through on unsupported frame types.
