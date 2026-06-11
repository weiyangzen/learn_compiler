# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.c`
- Purpose: owns iSCSI login/text key negotiation: socket I/O wrappers (`iscsi_login_rx_data`, `iscsi_login_tx_data`), default parameter table creation, text key decode/encode, negotiated-value validation, and projection of negotiated values into `iscsi_conn_ops` / `iscsi_sess_ops`.
- Important symbols/config: `iscsi_set_default_param` maps `TYPERANGE_*` to runtime `TYPE_*`; `iscsi_create_default_params` seeds the full RFC-style key set plus iSER keys; `iscsi_set_keys_to_negotiate` and `iscsi_set_keys_irrelevant_for_discovery` drive per-session state bits (`PSTATE_*`) based on normal vs discovery login and `iser`.
- Dependencies/integration/risk/study: depends heavily on macros and constants from [`iscsi_target_parameters.h`](#sourcesbpf-nextdriverstargetiscsiiscsi_target_parametersh), transport I/O via `rx_data`/`tx_data`, and `struct iscsit_conn` state; parsing mutates the input copy in place (`=` and `,` separators), error handling is mostly `-1`, and several branches special-case initiator quirks (`keys_workaround`, MXDSL/MRDSL rewriting), so study state transitions around proposer/acceptor roles and `MAXRECVDATASEGMENTLENGTH` carefully.
