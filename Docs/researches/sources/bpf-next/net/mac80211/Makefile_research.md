# Research: sources/bpf-next/net/mac80211/Makefile

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/Makefile`
- Builds `mac80211.o` when `CONFIG_MAC80211` is enabled and defines the module’s object inventory; this is the high-level composition map for RX/TX, crypto, management, rate control, mesh, and tests.
- Important configuration gates: `CONFIG_MAC80211_LEDS`, `CONFIG_MAC80211_DEBUGFS`, `CONFIG_MAC80211_MESH`, `CONFIG_PM`, `CONFIG_MAC80211_RC_MINSTREL`. `obj-y += tests/` always descends into `tests/`.
- Integration role: selects optional feature objects and rate control pieces, adds `wbrf.o`, and injects `-I$(src)` for `trace.o` plus global `ccflags-y += -DDEBUG`.
- Risks/study notes: unconditional `-DDEBUG` changes compile-time behavior for the whole directory; this file is the quickest way to trace feature-to-object coupling and confirm which source files are conditional versus always linked.
