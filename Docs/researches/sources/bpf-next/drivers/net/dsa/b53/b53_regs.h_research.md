# Research: sources/bpf-next/drivers/net/dsa/b53/b53_regs.h

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_regs.h`
- Purpose: register and bitfield map for B53 switch cores.
- Important symbols: page selectors (`B53_CTRL_PAGE`, `B53_VLAN_PAGE`, `B53_ARLIO_PAGE`, etc.), control/status bits, ARL/VLAN/Jumbo/EAP/EEE register definitions, and chip-specific format variants such as `*_25`, `*_63XX`, `*_89`.
- Dependencies/integration: consumed everywhere in the B53 stack, especially `b53_common.c` and the bus backends. It effectively defines the ABI between software and Broadcom switch hardware.
- Risks/study notes: many registers reuse names with per-family offsets/encodings, so the suffixes are semantically important. If tracing a behavior, map both the page/offset and the family-specific encoding path chosen in `b53_common.c`.
