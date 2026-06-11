# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/debug.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/debug.c`
Implements ath9k-specific debugfs, stat accumulation, reset triggers, register access/dumps, ethtool stats, and a large amount of diagnostic presentation code. Important symbols are `ath9k_init_debug`, `ath9k_deinit_debug`, stat updaters like `ath_debug_stat_interrupt`/`ath_debug_stat_tx`, and writable debugfs controls such as `reset`, `ani`, `regidx`/`regval`, `tpc`, and `nf_override`; compile-time blocks gate optional BTCOEX/WOW/DYNACK views. It depends on shared debug helpers, DFS/spectral init, power-save wrappers for register access, and many driver-private stats structures; it is the main observability/control plane for developers. Risks are obvious: writable debugfs can alter live hardware state, regdump/register files bypass abstraction layers, and many reads are only weakly synchronized with live device activity.
