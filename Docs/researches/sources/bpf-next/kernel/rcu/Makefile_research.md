# Research: sources/bpf-next/kernel/rcu/Makefile

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/Makefile`
Purpose: build manifest for RCU implementation and test objects.

Important symbols/configuration: unconditional `obj-y += update.o sync.o`; conditional inclusion of `srcutree.o`, `srcutiny.o`, `rcutorture.o`, `rcuscale.o`, `refscale.o`, `tree.o`, `tiny.o`, and `rcu_segcblist.o`. `KCOV_INSTRUMENT := n` disables coverage instrumentation for this directory; `KCSAN` adds frame-pointer/debug flags.

Dependencies: directly keyed by Kconfig symbols such as `CONFIG_TREE_RCU`, `CONFIG_TINY_RCU`, `CONFIG_RCU_SCALE_TEST`, and `CONFIG_RCU_NEED_SEGCBLIST`.

Integration role: ties the Kconfig choices to concrete compiled objects. The segmented callback list implementation only builds when some RCU flavor requires it.

Risks: disabling KCOV is deliberate because coverage would be nondeterministic here; test infrastructure relying on KCOV should not expect signal from these files. `KCSAN` special flags imply concurrency debugging needs better unwindability in this directory.

Study notes: useful as a map of which implementation families exist and when `rcuscale.o` is present. It also shows that both core update/sync objects are always part of RCU regardless of flavor.
