# Research: sources/bpf-next/fs/dlm/config.h

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/dlm/config.h`
- Purpose: shared DLM configuration definitions and exported query APIs.
- Important symbols/configuration: `DLM_MAX_SOCKET_BUFSIZE`, `DLM_MAX_ADDR_COUNT`, protocol constants `DLM_PROTO_TCP`/`DLM_PROTO_SCTP`, `struct dlm_config_node`, `struct dlm_config_info`, and `dlm_rhash_rsb_params`.
- Dependencies: DLM constant sizes/types such as `DLM_LOCKSPACE_LEN`, socket address storage, rhashtable.
- Integration role: header consumed by DLM core/transport code to read config snapshots and global transport defaults.
- Risks: config structs are part of internal cross-module ABI, so field semantics must stay consistent with configfs population in `config.c`.
- Study notes: pair with `config.c` to map each configfs attribute to a concrete field and exported helper.
