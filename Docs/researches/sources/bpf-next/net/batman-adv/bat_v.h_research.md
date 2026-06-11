# Research: sources/bpf-next/net/batman-adv/bat_v.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_v.h`
- Purpose: public BATMAN_V API with config-dependent stubs.
- Important symbols/config: real functions under `CONFIG_BATMAN_ADV_BATMAN_V`; no-op/zero-return inline fallbacks otherwise.
- Dependencies: `main.h`.
- Integration role: keeps callers simple regardless of whether BATMAN_V was compiled.
- Risks: compile-time feature absence silently degrades to stubs; callers must not assume BATMAN_V internals exist.
- Study notes: standard kernel pattern for optional feature exposure.
