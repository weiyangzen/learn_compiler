# Research: sources/bpf-next/net/netlabel/netlabel_cipso_v4.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_cipso_v4.h`
- Purpose: header describing the CIPSOv4 Generic Netlink ABI and init entrypoint.
- Important symbols: command enums `NLBL_CIPSOV4_C_*`, attribute enums `NLBL_CIPSOV4_A_*`, `NLBL_CIPSOV4_A_MAX`, `netlbl_cipsov4_genl_init()`.
- Dependencies: `net/netlabel.h`; the comments define expected nesting for tags, level mappings, and category mappings.
- Integration role: shared protocol description for user-kernel Netlink messages handled in `netlabel_cipso_v4.c`.
- Risks: comments mark `NLBL_CIPSOV4_A_MLSCATLST` as required for transition mappings, while the implementation allows it to be absent; consumers should trust code over comments when auditing behavior.
- Study notes: the attribute layout is richer than CALIPSO because CIPSO transition DOIs encode tag ordering and MLS level/category translation tables.
