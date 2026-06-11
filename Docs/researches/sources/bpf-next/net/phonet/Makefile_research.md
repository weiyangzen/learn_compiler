# Research: sources/bpf-next/net/phonet/Makefile

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/Makefile`
Purpose: object composition for the Phonet subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_PHONET) += phonet.o pn_pep.o`
- `phonet-y` aggregates device, netlink, socket, datagram, sysctl, and family-core files.
- `pn_pep-y` builds pipe endpoint support from `pep.o` and `pep-gprs.o`.

Dependencies:
- Tied directly to `CONFIG_PHONET`.

Integration role:
- Shows the subsystem split: core family/socket/device logic in `phonet.o`; pipe endpoint support in `pn_pep.o`.

Risks:
- Build linkage reveals that PEP/GPRS support is not a separate config knob here.

Study notes:
- Good quick map of the subsystem structure.
