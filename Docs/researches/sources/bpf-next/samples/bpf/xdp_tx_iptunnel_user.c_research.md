# Research: sources/bpf-next/samples/bpf/xdp_tx_iptunnel_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_user.c`
- Purpose: CLI loader/control-plane for the XDP IP-tunnel encapsulation sample.
- Key pieces: parses interface, VIP address/port range, protocol, tunnel source/destination IPs, destination MAC, timeout, and mode flags; populates `vip2tnl` for each port in the range; attaches the XDP program from `argv[0]_kern.o`; polls `rxcnt` and prints per-protocol rates.
- Integration/risk/study notes: depends on the common header for exact key/value layout; detach logic mirrors other XDP loaders by comparing stored `prog_id`; `parse_ports()` mistakenly uses `optarg` internally instead of its `port_str` parameter, which works through current call flow but is a brittle API pattern.
