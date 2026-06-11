# Research: sources/bpf-next/net/batman-adv/bat_v_elp.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_v_elp.h`
- Purpose: declarations for BATMAN_V ELP interface and RX hooks.
- Important symbols: enable/disable/activate/primary-set functions and `batadv_v_elp_packet_recv()`.
- Dependencies: `main.h`, `struct sk_buff`.
- Integration role: boundary between BATMAN_V orchestration and ELP implementation.
- Risks: none locally.
- Study notes: pairs directly with `bat_v_elp.c`; only exposes lifecycle and RX entry points.
