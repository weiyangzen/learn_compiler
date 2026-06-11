# Research: sources/bpf-next/net/netfilter/xt_comment.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_comment.c`
- Purpose: no-op `comment` match used only to attach text metadata to rules.
- Key symbols: `comment_mt()` always returns `true`; single family-unspecified registration.
- Dependencies: only UAPI struct size enforcement through `xt_comment_info`.
- Integration role: user-visible documentation aid with zero packet semantics.
- Risks/study notes: there is intentionally no validation or side effect; useful baseline example of minimal xtables match wiring.
