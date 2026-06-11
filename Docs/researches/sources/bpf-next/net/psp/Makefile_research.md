# Research: sources/bpf-next/net/psp/Makefile

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/Makefile`
Purpose: object composition for PSP support.

Important symbols/configuration:
- `obj-$(CONFIG_INET_PSP) += psp.o`
- `psp-y := psp_main.o psp_nl.o psp_sock.o psp-nl-gen.o`

Dependencies:
- Tied to `CONFIG_INET_PSP`.

Integration role:
- Shows a split between core/device logic, netlink control, socket integration, and generated netlink boilerplate.

Risks:
- Generated `psp-nl-gen.o` is part of the ABI surface and must stay in sync with the YAML spec.

Study notes:
- Useful roadmap: `psp_main.c` for core datapath, `psp-nl-gen.*` for generic-netlink contract.
