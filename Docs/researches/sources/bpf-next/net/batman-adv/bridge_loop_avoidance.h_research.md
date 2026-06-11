# Research: sources/bpf-next/net/batman-adv/bridge_loop_avoidance.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/bridge_loop_avoidance.h`
- Purpose: public BLA API with feature-gated stubs when `CONFIG_BATMAN_ADV_BLA` is disabled.
- Important symbols: `batadv_bla_rx/tx`, backbone-query helpers, claim/netlink dump functions, status/origin updates, init/free, and `batadv_bla_is_loopdetect_mac()` for the `BA:BE` loopdetect prefix.
- Dependencies/integration: included by DAT, hard-interface, and receive/transmit paths to make BLA optional at build time without `#ifdef` spread elsewhere.
- Risks/study notes: disabled-mode stubs are not uniform semantically (`batadv_bla_init()` returns `1`, claim checks return `true`, dump calls return `-EOPNOTSUPP`); callers must already encode those expectations.
