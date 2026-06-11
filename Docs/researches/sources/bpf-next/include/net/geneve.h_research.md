# Research: sources/bpf-next/include/net/geneve.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/geneve.h`
- Purpose: Geneve tunnel wire-format definitions and lightweight device helpers.
- Important symbols: `struct geneve_opt`, `struct genevehdr`, `GENEVE_UDP_PORT`, `GENEVE_CRIT_OPT_TYPE`, and `netif_is_geneve()`.
- Dependencies/integration: depends on UDP tunnel infrastructure and `net_device` link-ops string matching; optional fallback-device creation is available under `CONFIG_INET`.
- Risks/study notes: bitfield layout is endian-sensitive; option/header flexible arrays imply callers must compute lengths from `opt_len` carefully.
