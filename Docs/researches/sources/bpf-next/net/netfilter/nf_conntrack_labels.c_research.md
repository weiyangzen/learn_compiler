# Research: sources/bpf-next/net/netfilter/nf_conntrack_labels.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_labels.c`
- Purpose: atomic update/accounting helpers for conntrack label bits stored in the conntrack extension area.
- Important symbols/config: low-level bit updater `replace_u32`; exported APIs `nf_connlabels_replace`, `nf_connlabels_get`, and `nf_connlabels_put`.
- Dependencies: conntrack labels extension lookup (`nf_ct_labels_find`) and event cache notification (`nf_conntrack_event_cache(IPCT_LABEL, ct)`).
- Integration role: provides the backend used by control paths such as netlink to replace label bitsets and notify listeners when labels change.
- Risks: `nf_connlabels_replace` silently truncates to the on-object label capacity and clears remaining words after the provided range; absent label extension returns `-ENOSPC`; mask semantics are easy to misread because the caller passes a positive mask and `replace_u32` receives its inverse.
- Study notes: the update model is “replace selected bits atomically, then zero-pad tail words”; `nf_connlabels_get/put` track per-net usage counts and enforce bounds via `NF_CT_LABELS_MAX_SIZE`.
