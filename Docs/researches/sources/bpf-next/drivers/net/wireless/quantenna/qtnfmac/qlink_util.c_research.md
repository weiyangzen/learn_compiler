# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.c`
- Purpose: translation helpers between QLINK ABI values and cfg80211/nl80211/kernel wireless structures.
- Important symbols: `qlink_iface_type_to_nl_mask`, `qlink_chan_width_mask_to_nl`, `qlink_chandef_q2cfg`, `qlink_chandef_cfg2q`, ACL/regulatory/channel flag converters, and `qtnf_utils_is_bit_set`.
- Dependencies: `<linux/nl80211.h>`, cfg80211 channel definitions, and QLINK enums/structs from `qlink.h`.
- Integration role: isolates representation mismatches so higher-level command/event code can stay closer to cfg80211 semantics.
- Risks: `qlink_chanwidth_to_nl` and `qlink_chanwidth_nl_to_qlink` return `-1` through unsigned/enum return types, so callers may silently carry invalid width values. `qlink_chandef_cfg2q` only fills a subset of `struct qlink_channel`; unused fields remain caller-owned. `qlink_utils_chflags_cfg2q` maps only part of the cfg80211 flag set.
- Study notes: these helpers document the intended correspondence between QLINK enums and nl80211, especially around channel width, DFS state, and regulatory rules.
