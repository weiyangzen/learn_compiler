# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_defs.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/cxgb3_defs.h`
- Purpose: small helper header for TID table lookups in the cxgb3 offload path.
- Important symbols/configuration: `atid2entry()`, `stid2entry()`, `lookup_tid()`, `lookup_stid()`, `lookup_atid()`, plus `VALIDATE_TID`.
- Dependencies: `linux/skbuff.h`, `net/tcp.h`, `t3cdev.h`, and `cxgb3_offload.h` for `tid_info` and TID-table entry types.
- Integration role: centralizes translation from hardware TID/ATID/STID numbers into software connection/listener structures.
- Risks: pointer-range checks in `lookup_stid()`/`lookup_atid()` assume table layout and freelist encoding conventions; misuse with corrupted tables could produce subtle false negatives rather than hard failures.
- Study notes: `lookup_tid()` additionally requires a non-NULL `client`, so “present in range” and “active/owned” are intentionally distinct.
