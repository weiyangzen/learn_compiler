# Research: sources/bpf-next/net/netfilter/xt_devgroup.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_devgroup.c`
- Purpose: `devgroup` match against ingress/egress netdevice group IDs.
- Key symbols: `devgroup_mt()` tests `xt_in(par)->group` and `xt_out(par)->group` with masks and per-direction inversion; `devgroup_mt_check_hooks()` restricts where source vs destination matching is legal.
- Dependencies/integration: depends on interface metadata rather than packet headers; one `NFPROTO_UNSPEC` match.
- Risks/study notes: hook validation is important because `xt_in()`/`xt_out()` are not meaningful in all chains; match flags are minimal and explicitly validated.
