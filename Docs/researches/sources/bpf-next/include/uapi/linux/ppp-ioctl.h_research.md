# Research: sources/bpf-next/include/uapi/linux/ppp-ioctl.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/ppp-ioctl.h`
- Purpose/integration: ioctl and socket-filter-facing control API for PPP units/channels, flags, compression setup, NP modes, debug, idle stats, and L2TP stats.
- Key symbols/deps: depends on `linux/types.h`, `linux/compiler.h`, `linux/ppp_defs.h`; defines flag bitfield `SC_*`, `struct npioctl`, `struct ppp_option_data`, `struct pppol2tp_ioc_stats`, and many `PPPIOC*` command macros.
- Risks/study notes: this header mixes plain integers, pointers (`__user *ptr`), bitfields, socket filter structs, and multiple idle-time ABI variants (`ppp_idle`, `ppp_idle32`, `ppp_idle64`); userspace must choose the matching ioctl/data layout carefully.
