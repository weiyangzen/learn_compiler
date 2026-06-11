# Research: sources/bpf-next/drivers/net/can/slcan/slcan-ethtool.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/slcan/slcan-ethtool.c`
- Adds ethtool private-flag plumbing for SLCAN, currently exposing only `err-rst-on-open` and delegating state changes to `slcan_err_rst_on_open()` / `slcan_enable_err_rst_on_open()`.
- Risks/study notes: this is control-plane only; it depends on the core refusing changes while the netdev is running, so user-visible mutability is intentionally limited.
