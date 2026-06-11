# Research: sources/bpf-next/include/linux/netfilter/nfnetlink_osf.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nfnetlink_osf.h`
- Purpose: OS fingerprinting data structures and matcher entry points.
- Key symbols: `osf_fmatch_states`, global `nf_osf_fingers[2]`, `nf_osf_finger`, `nf_osf_data`, `nf_osf_match()`, `nf_osf_find()`.
- Dependencies/integration: depends on uapi fingerprint description types and sk_buff/net_device context from packet path.
- Risks/study notes: global finger lists are externally visible here; matching outcome distinguishes header match vs option mismatch.
