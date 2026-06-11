# Research: sources/bpf-next/drivers/ssb/scan.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/scan.c`
Central SSB enumerator: names cores with `ssb_core_name()`, maps/reads bus windows per host type, derives fallback chip/core counts for older devices, and populates `bus->devices[]` plus singleton pointers like `bus->chipco.dev` and `bus->pcicore.dev`. It depends on host-specific switch/read helpers from PCI/PCMCIA/SDIO backends and on SSB register definitions from `ssb_regs.h`. Risks/study points: non-ChipCommon fallback identification is heuristic, extra 802.11 cores are dropped except for a short PCI-ID allowlist, and the PCMCIA scan path switches segments inline without checking those return codes.
