# Research: sources/bpf-next/net/batman-adv/bat_iv_ogm.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_iv_ogm.h`
- Purpose: minimal export for BATMAN_IV initialization.
- Important symbols: `batadv_iv_init()`.
- Dependencies: includes `main.h`.
- Integration role: lets the broader module initialize BATMAN_IV support without exposing internals.
- Risks: none locally.
- Study notes: intentionally tiny; implementation details are all in `bat_iv_ogm.c`.
