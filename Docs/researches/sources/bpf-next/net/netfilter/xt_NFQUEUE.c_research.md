# Research: sources/bpf-next/net/netfilter/xt_NFQUEUE.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_NFQUEUE.c`
- Purpose: `NFQUEUE` target sending packets to netfilter queue(s), with multiple UAPI revisions for queue fanout and bypass flags.
- Key symbols: `nfqueue_tg[_v1/_v2/_v3]()`, global `jhash_initval`, `nfqueue_tg_check()`, four revision registrations.
- Dependencies: `nfqueue_hash`, NF verdict encoding macros, SMP CPU selection for `NFQ_FLAG_CPU_FANOUT`.
- Integration role: bridge from iptables rules to userspace packet processing queues.
- Risks/study notes: revision-specific flag masks matter; queue range must stay within 16-bit verdict space; hashing seed is initialized lazily in checkentry.
