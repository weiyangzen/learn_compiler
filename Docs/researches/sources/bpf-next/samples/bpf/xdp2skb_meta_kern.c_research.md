# Research: sources/bpf-next/samples/bpf/xdp2skb_meta_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp2skb_meta_kern.c`
- Purpose: minimal cooperating XDP/TC sample showing how XDP `data_meta` can communicate a value to later TC ingress processing by transferring it into `skb->mark`.
- Key pieces: `struct meta_info { __u32 mark; }` is stored in `data_meta`; `xdp_mark` reserves metadata with `bpf_xdp_adjust_meta()`, validates space, writes `mark = 42`, and passes the packet; `tc_mark` checks whether metadata exists and sets `ctx->mark` to `42` or fallback `41`.
- Integration/risk/study notes: designed to be loaded by the shell script or manually with iproute2 commands in the comment block; correctness depends on driver support for XDP metadata; TC side must treat absence of `data_meta` as normal because not all ingress packets come from the XDP program.
