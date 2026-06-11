# Research: sources/bpf-next/samples/bpf/xdp2skb_meta.sh

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp2skb_meta.sh`
- Purpose: convenience script for loading or unloading a cooperating XDP+TC sample that passes metadata from XDP to skb context.
- Key pieces: option parsing supports `--dev`, `--flush`, `--list`, `--verbose`, and `--dry-run`; `attach_tc_mark()` loads TC section `tc_mark`; `attach_xdp_mark()` loads XDP section `xdp_mark`; `flush_*` and `list_*` manage current state.
- Integration/risk/study notes: directly targets `xdp2skb_meta_kern.o` in the same directory and uses `ip`/`tc`; it intentionally avoids libbpf and relies on iproute2 loaders; only one device is handled at a time and tc attachment is ingress-only.
