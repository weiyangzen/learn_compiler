# Research: sources/bpf-next/net/mac802154/cfg.h

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/cfg.h`
- Purpose: exposes the cfg802154 ops table for subsystem registration.
- Important symbols: `extern const struct cfg802154_ops mac802154_config_ops;`
- Dependencies: cfg802154 type definitions.
- Integration role: single-symbol header wiring `cfg.c` into the rest of mac802154.
- Risks: none.
- Study notes: minimal header; the real behavior is entirely in `cfg.c`.
