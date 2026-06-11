# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.h

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.h`
- Purpose: T1 TP public declarations plus a transport MIB snapshot layout.
- Important symbols: `TP_MAX_RX_COALESCING_SIZE`, `struct tp_mib_statistics` with IP/TCP counters mirrored as hi/lo words, opaque `struct petp`, and the TP control API (`create/destroy`, interrupt ops, checksum offload setters, reset).
- Dependencies: `common.h` for `adapter_t` and `tp_params`.
- Integration role: exposes TP control functionality to the rest of the cxgb driver without leaking the implementation struct.
- Risks/study notes: this header duplicates a MIB layout conceptually similar to `cxgb3/common.h`’s `tp_mib_stats`; keep T1 vs T3 generations separate when comparing structures.
