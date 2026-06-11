# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.h

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iscsi.h`
- Purpose: iSCSI subsystem declarations and compile-time stubs when `CONFIG_QED_ISCSI` is disabled.
- Important symbols: `struct qed_iscsi_info`, `qed_iscsi_alloc/setup/free`, `qed_get_protocol_stats_iscsi`, and the disabled-config inline stubs.
- Configuration/constants: behavior is gated by `IS_ENABLED(CONFIG_QED_ISCSI)`.
- Dependencies: includes `tcp_common`, `qed_iscsi_if`, `qed_chain`, `qed_mcp`, `qed_sp`, and core `qed` headers; the struct stores callback context and a free-list lock for connection reuse.
- Integration role: small public surface used by core driver bring-up/teardown and MCP stats collection, while hiding the larger implementation in `qed_iscsi.c`.
- Risks: disabled-config stubs return `-EINVAL` or no-op, so callers must tolerate feature absence cleanly.
- Study notes: this header mainly documents ownership of `qed_iscsi_info`; all interesting behavior lives in `qed_iscsi.c`.
