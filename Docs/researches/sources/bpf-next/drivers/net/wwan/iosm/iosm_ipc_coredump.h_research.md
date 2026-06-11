# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_coredump.h`
- Purpose: packed coredump metadata structures and helper prototypes for the IOSM devlink coredump path.
- Important symbols: `struct iosm_cd_list_entry`, `struct iosm_cd_list`, `struct iosm_cd_table`, `MAX_CD_LIST_SIZE`, `MAX_DATA_SIZE`, `MAX_SIZE_LEN`.
- Dependencies/integration: included by `iosm_ipc_coredump.c` and devlink code; structures clearly mirror a modem-provided binary format.
- Risks: flexible-array packed structs are ABI-sensitive and assume little-endian modem encoding.
- Study notes: filename length is inherited from `IOSM_MAX_FILENAME_LEN`, so the coredump-table ABI is partly defined in another header.
