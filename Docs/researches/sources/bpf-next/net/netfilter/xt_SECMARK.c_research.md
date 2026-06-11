# Research: sources/bpf-next/net/netfilter/xt_SECMARK.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_SECMARK.c`
- Purpose: `SECMARK` target applying LSM security labels to packets.
- Key symbols: global `mode`, `checkentry_lsm()`, `secmark_tg()`, revision-0/1 adapters preserving older UAPI.
- Dependencies: LSM hooks `security_secctx_to_secid`, `security_secmark_relabel_packet`, security secmark refcount APIs.
- Integration role: packet metadata mutator for SELinux/LSM-aware firewall policy, valid only in `mangle` or `security`.
- Risks/study notes: module enforces one global mode across rules; destroy decrements LSM secmark refcount based on global mode, so mode consistency is important.
