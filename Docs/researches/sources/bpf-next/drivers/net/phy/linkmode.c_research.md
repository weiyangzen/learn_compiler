# Research: sources/bpf-next/drivers/net/phy/linkmode.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/linkmode.c`
- Purpose: small utility module implementing pause capability resolution and advertisement encoding for ethtool linkmode bitmaps.
- Important symbols/config: `linkmode_resolve_pause()` computes effective TX/RX pause from local and partner advertisements per 802.3 rules; `linkmode_set_pause()` maps desired `tx`/`rx` booleans to `Pause` and `Asym_Pause` advertisement bits.
- Dependencies: only `linux/linkmode.h`; exported via `EXPORT_SYMBOL_GPL` for reuse across phylib/networking code.
- Integration role: pure helper layer, no driver registration. Other PHY/MAC code can call these functions during autoneg resolution or ethtool pause configuration.
- Risks: none in control flow, but the comments explicitly document semantic ambiguity in representing desired tx/rx pause with only two advertisement bits; callers must understand that “requested” pause and “resolved” pause are not perfectly invertible.
- Study notes: this file is useful background for any driver that manipulates pause bits manually; the comment blocks are effectively the spec summary.
