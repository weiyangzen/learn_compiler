# Research: sources/bpf-next/net/mac802154/Makefile

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/Makefile`
- Purpose: object composition for the mac802154 subsystem.
- Important symbols/configuration: `obj-$(CONFIG_MAC802154) += mac802154.o`; composite object list includes `main.o rx.o tx.o mac_cmd.o mib.o iface.o llsec.o util.o cfg.o scan.o trace.o`; `CFLAGS_trace.o := -I$(src)` adjusts include path for generated/trace content.
- Dependencies: gated entirely by `CONFIG_MAC802154`.
- Integration role: shows the subsystem decomposition and that `cfg.o`, `iface.o`, and `llsec.o` are first-class pieces of the stack.
- Risks: none in logic, but the object list is useful for identifying unseen neighboring files that these visible files likely collaborate with.
- Study notes: treat this as the module map for the 802.15.4 subset.
