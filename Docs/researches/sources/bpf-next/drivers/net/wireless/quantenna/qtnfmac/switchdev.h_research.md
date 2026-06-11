# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/switchdev.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/switchdev.h`
- Purpose: tiny compatibility wrapper for marking skbs as already hardware-forwarded/flooded when switchdev is enabled.
- Important symbols: `qtnfmac_switch_mark_skb_flooded`.
- Dependencies: `CONFIG_NET_SWITCHDEV` and `struct sk_buff`.
- Integration role: lets upper code call one helper regardless of switchdev configuration.
- Risks: no-op when switchdev is disabled; callers must tolerate that semantic downgrade.
- Study notes: this is build-time feature gating, not logic-heavy code.
