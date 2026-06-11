# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar955x_1p0_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar955x_1p0_initvals.h`
- Purpose: primary AR955x 1.0 init-value header; it looks like a “base donor” for later QCA95xx derivatives because it carries full MAC/baseband/radio/SOC data plus many gain/postamble tables.
- Important symbols: shared aliases to `ar9300_2p2_*` for SOC/RX gain/common TXFIR; native tables include `ar955x_1p0_radio_core`, `ar955x_1p0_baseband_core`, `ar955x_1p0_mac_core`, `ar955x_1p0_soc_preamble`, `ar955x_1p0_mac_postamble`, gain bounds, `modes_fast_clock`, and large `[9]` TX-gain tables for `xpa` and `no_xpa`.
- Dependencies: relies on prior headers for `ar9300_2p2_*`, `ar9300Common_*`, and likely `ar9331_1p1_mac_postamble` elsewhere in ath9k. The 9-column gain tables encode six 5 GHz band segments plus two 2 GHz modes.
- Integration role: feeds ath9k’s revision-aware init path for a 3-chain radio/baseband design; later headers reuse it via `#define` aliasing instead of duplicating identical tables.
- Risks: column ordering is critical and not type-safe; many similar tables differ by only a few registers, making review prone to copy/paste mistakes; `baseband_postamble` and `mac_postamble` contain timing-sensitive per-mode values that can silently break channel operation.
- Study notes: this file is a useful “reference implementation” for ath9k initval headers because it contains complete domains and clear reuse boundaries; compare it against `ar953x` and `ar956x` to see what later SoCs override versus inherit.
