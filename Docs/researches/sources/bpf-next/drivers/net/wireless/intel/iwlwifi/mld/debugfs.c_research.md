# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.c`
Adds a large debugfs control surface for root MLD state, per-vif knobs, per-link directories, and per-link-sta rate/TLC controls. Notable commands include forced NMI/restart, echo, TAS status dump, raw RX packet injection, HE sniffer params, low-latency toggles, beacon IE injection, TWT operations, and MLO scan triggering; many paths send firmware/DHC commands or call directly into RX/scan/AP logic.

This file integrates debugfs with firmware command transport, mac80211 objects, and helper macros from `debugfs.h`. Risks/study notes: many entries are intentionally disruptive, input parsing is manual and brittle, and raw injection paths (`inject_packet`, beacon IE injection) bypass normal validation and are useful research targets for driver test/debug behavior.
