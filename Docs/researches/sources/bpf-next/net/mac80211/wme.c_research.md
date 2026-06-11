# Research: sources/bpf-next/net/mac80211/wme.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wme.c`
- Purpose: WME/802.11e queue selection and QoS header population for outbound traffic.
- Important symbols: `ieee802_1d_to_ac[]` default user-priority to access-category mapping; `wme_downgrade_ac()` and `ieee80211_downgrade_queue()` enforce ACM downgrades and reserved-TID remapping; `ieee80211_select_queue_80211()` classifies already-formed 802.11 frames; `ieee80211_select_queue()` classifies Ethernet-originated frames via cfg80211 QoS mapping; `ieee80211_set_qos_hdr()` writes TID/Ack policy/mesh QoS bits.
- Dependencies: skb priority/hash handling, cfg80211 QoS classification, `ieee80211_i.h` station/interface state, mesh-specific QoS semantics.
- Integration role: sits early in TX path to decide AC/TID placement and later in frame construction to stamp the QoS control field consistently with per-interface no-ack and mesh rules.
- Risks: subtle policy issues around ACM downgrades, reserved TID handling, and injected frames. Priority rewriting affects aggregation and admission-control behavior, so misclassification can create performance or interoperability issues.
- Study notes: read it as two stages: classify packet priority, then serialize that priority into QoS header bits. Mesh and control-port special cases are the notable branches.
