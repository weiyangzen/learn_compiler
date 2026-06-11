# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc_defs.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc_defs.h`
- Purpose: fixed ABI for the shared-memory region layout and per-region flag semantics.
- Important symbols: `QTN_IPC_REG_HDR_SZ`, `QTN_IPC_REG_SZ`, `QTN_IPC_MAX_DATA_SZ`, flags `QTNF_SHM_IPC_NEW_DATA`/`ACK`, `struct qtnf_shm_ipc_region`.
- Dependencies: only kernel types/macros.
- Integration role: shared header between producer and consumer sides; `shm_ipc.c` uses compile-time assertions against these sizes.
- Risks: these constants are transport ABI. Any size/layout change must be mirrored by peer firmware. The `__packed` header is tiny, so endianness/unaligned access handling matters.
- Study notes: headroom is a 32-byte reserved area even though only `flags` and `data_len` are currently defined.
