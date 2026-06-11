# Research: sources/bpf-next/include/uapi/linux/sock_diag.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/sock_diag.h`
- Purpose: generic socket-diagnostic netlink request basics and shared meminfo/BPF-storage attribute IDs.
- Important symbols/config: request types `SOCK_DIAG_BY_FAMILY`, `SOCK_DESTROY`, `struct sock_diag_req`, `SK_MEMINFO_*`, destruction multicast groups `SKNLGRP_*`, and BPF storage request/response enums.
- Dependencies/integration: base header for family-specific diag protocols such as inet_diag and smc_diag.
- Risks: there is an apparent typo in `SK_DIAB_BPF_STORAGE_REP_MAX`; consumers should use exactly what the header exports for compatibility.
- Study notes: small foundation header; family-specific headers supply the real payloads.
