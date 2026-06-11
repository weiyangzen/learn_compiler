# Research: sources/bpf-next/include/soc/tegra/bpmp-abi.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/bpmp-abi.h`
This is the core BPMP IPC ABI contract: it defines the on-wire MRQ request/response headers, global flags (`BPMP_MAIL_DO_ACK`, `BPMP_MAIL_RING_DB`, `BPMP_MAIL_CRC_PRESENT`), buffer minima (`MSG_MIN_SZ`, `MSG_DATA_MIN_SZ`), MRQ numeric IDs, error codes, and the packed payload structs for many BPMP services. Important symbols are `struct mrq_request`/`struct mrq_response`, the CRC semantics embedded in `flags`, `MAX_CPU_MRQ_ID`, and the many platform-conditional MRQ payloads guarded by `bpmp_t*`, `bpmp_safe`, `bpmp_th500`, `bpmp_tb500`, etc. It depends mainly on fixed-width integer types plus compiler packing/anonymous-union support, and it is the shared schema consumed by Linux BPMP clients such as `bpmp.h`, clock/reset/powergate drivers, and firmware peers. Main risks are ABI fragility from `__packed` structs, variable-length payload rules, platform-specific command availability, mixed conventions for where status lives, and subtle CRC/length handling differences; study it top-down from header framing, then common MRQs (`PING`, `QUERY_ABI`, `CLK`, `PG`, `THERMAL`), then the platform-specific extensions.
