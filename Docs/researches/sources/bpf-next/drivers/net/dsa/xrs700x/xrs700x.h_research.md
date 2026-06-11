# Research: sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x.h

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x.h`
- Purpose: private shared header for XRS700x core/frontends.
- Important symbols: `struct xrs700x_info`, `struct xrs700x_port` for per-port counter state, `struct xrs700x` as global driver state, and exported alloc/register/remove/shutdown helpers.
- Dependencies/integration: frontends populate `regmap` and call into the shared registration helpers; the core fills `ds`, `ports`, and `regmap_field` members.
- Risks: `struct xrs700x` stores only a few selected `regmap_field`s, so any new port-state bitfields need explicit expansion in the core.
- Study notes: the header is intentionally small because register definitions live in `xrs700x_reg.h`, not in this prompt.
