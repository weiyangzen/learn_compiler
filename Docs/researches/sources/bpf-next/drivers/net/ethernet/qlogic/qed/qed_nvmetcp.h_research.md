# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp.h`
- Purpose: declares NVMe/TCP driver-private state, per-connection state, protocol constants, and compile-time stubs when `CONFIG_QED_NVMETCP` is disabled.
- Important symbols: `QED_NVMETCP_FW_CQ_SIZE`, TCP timer defaults, `struct qed_nvmetcp_info` for pool/event state, `struct qed_hash_nvmetcp_con` for `cdev->connections`, and `struct qed_nvmetcp_conn` carrying queue, TCP, and NVMe/TCP offload fields.
- Dependencies: pulls in QED core, HSI, MCP/SPQ headers, chain support, and the public NVMe/TCP interface header.
- Integration role: shared contract between `qed_nvmetcp.c` and other driver components; its struct layout is the in-memory source used to populate firmware ramrods.
- Risks: `free_on_delete` is present but not exercised in the visible implementation, so ownership conventions must be learned from adjacent code. `abortive_dsconnect` appears misspelled and propagates into implementation, which is harmless internally but easy to misread.
- Study notes: the disabled-config inline stubs return `-EINVAL` for allocation and no-op for setup/free, so callers must handle “feature compiled out” cleanly.
