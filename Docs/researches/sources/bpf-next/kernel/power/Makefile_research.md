# Research: sources/bpf-next/kernel/power/Makefile

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/Makefile`
- Purpose: build rules for `kernel/power`.
- Important configuration: `CONFIG_DYNAMIC_DEBUG` adds `-DDEBUG` to `swap.o`, `snapshot.o`, and `energy_model.o`; `KASAN_SANITIZE_snapshot.o := n` disables KASAN for snapshot code.
- Object selection: core PM pieces are added conditionally (`main.o`, `suspend.o`, `hibernate.o`, `autosleep.o`, `wakelock.o`, etc.) based on Kconfig symbols.
- Energy model integration: `CONFIG_ENERGY_MODEL` builds `em.o` from `energy_model.o`, and `CONFIG_NET` further appends `em_netlink_autogen.o` and `em_netlink.o`.
- Study notes: this file is the authoritative source for whether the new energy-model netlink path is compiled; no code inference is needed beyond these object lists.
