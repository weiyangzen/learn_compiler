# Research: sources/bpf-next/net/netlabel/netlabel_calipso.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_calipso.h`
- Purpose: public internal header for CALIPSO NetLabel commands, attributes, and wrapper API declarations.
- Important symbols: command enums `NLBL_CALIPSO_C_*`, attribute enums `NLBL_CALIPSO_A_*`, `NLBL_CALIPSO_A_MAX`, and declarations for DOI/socket/request/skbuff/cache helpers.
- Dependencies: `net/netlabel.h`, `net/calipso.h`; `netlbl_calipso_genl_init()` is compiled to a stub returning `0` when `CONFIG_IPV6` is disabled.
- Integration role: defines the Netlink ABI used by `netlabel_calipso.c` and exposes the CALIPSO wrapper surface used by `netlabel_kapi.c` and domain-hash teardown paths.
- Risks: ABI comments state only DOI and mapping type are carried for LIST/LISTALL; feature availability is compile-time gated by IPv6.
- Study notes: this is the contract file for both the Generic Netlink family and the internal CALIPSO shim layer.
