# Research: sources/bpf-next/drivers/remoteproc/ti_k3_common.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_k3_common.c`
- Shared implementation for TI K3 DSP/M4/R5-style remoteproc drivers: mailbox receive/send, local/global reset control via TI-SCI, internal/reserved memory discovery, DA→VA translation, and IPC-only resource-table access.
- Important symbols: `k3_rproc_mbox_callback()`, `k3_rproc_kick()`, `k3_rproc_prepare()/unprepare()/start()/stop()`, `k3_get_loaded_rsc_table()`, `k3_rproc_da_to_va()`, `k3_rproc_of_get_memories()`, `k3_reserved_mem_init()`.
- Dependencies: TI SCI processor/device APIs, omap mailbox payload conventions (`RP_MBOX_*`), reserved-memory DT setup, reset controls, and remoteproc core attach semantics.
- Integration role: factors out the K3 platform contract so per-core drivers mainly provide DT match data and any boot-address-specific start customization.
- Risks: IPC-only mode hardcodes resource-table size to 256 bytes; `k3_rproc_da_to_va()` accepts both remote-view and SoC-view addresses, which is useful but makes overlapping ranges more subtle; mailbox callback intentionally ignores certain high-value protocol messages and only forwards vring-like values.
- Study notes: the key conceptual split is module reset vs local reset; `.prepare()` powers memory access without starting execution, `.start()` only releases the final execution gate.
