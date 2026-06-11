# Research: sources/bpf-next/samples/bpf/xdp_fwd_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_fwd_user.c`
- Purpose: CLI to attach or detach the XDP forwarding sample on one or more interfaces and register them as eligible devmap egress ports.
- Key pieces: `do_attach()` attaches the selected XDP program and inserts `ifindex -> ifindex` into `xdp_tx_ports`; `do_detach()` confirms the currently attached program name matches `<app_name>_prog` before removing it; `-D` selects section `xdp_fwd_direct`, `-S` chooses skb mode, and `-d` switches to detach mode.
- Integration/risk/study notes: depends on `argv[0]_kern.o`, devmap support, and program-name stability; detach intentionally does not clean up the devmap entries; when load fails it explicitly hints about kernels lacking devmap lookup support.
