# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hsmp.c`
- Purpose: transport-agnostic HSMP core that validates mailbox messages, serializes access per socket, implements the miscdevice ioctl ABI, and exposes helpers to other HSMP components.
- Key symbols/config: `__hsmp_send_message()` performs the mailbox protocol with timeout/status decoding; `validate_message()` checks `hsmp_msg_desc_table` metadata from the arch header; exported helpers include `hsmp_send_message()`, `hsmp_msg_get_nargs()`, `hsmp_test()`, `hsmp_metric_tbl_read()`, `hsmp_get_tbl_dram_base()`, and `hsmp_cache_proto_ver()`.
- Dependencies/integration: relies on `struct hsmp_socket::amd_hsmp_rdwr` supplied by ACPI or platform transport, uses per-socket semaphores for mailbox serialization, and registers misc node `hsmp`.
- Risks/study notes: common global `hsmp_pdev` is shared across frontends; ioctl permissions are derived from file open mode and whether a message is GET vs SET; metric-table reads require exact buffer sizing and a prior protocol/DRAM-address setup.
