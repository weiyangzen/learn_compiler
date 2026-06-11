# Research: sources/bpf-next/fs/smb/common/smb2status.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/common/smb2status.h`
- Purpose: central SMB2/NTSTATUS constant catalog for client/server code, with values sourced from MS-ERREF and stored as little-endian 32-bit constants.
- Important symbols: `STATUS_SEVERITY_*`, `struct ntstatus`, and the large `STATUS_*`/`RPC_NT_*`/`DBG_*` macro set. Comments map each NT status to an expected Linux errno for later table generation.
- Dependencies: relies on kernel endian helpers/types like `cpu_to_le32`, `__le32`, `__constant_cpu_to_le32`.
- Integration role: shared protocol vocabulary for SMB error decoding/translation; the comment explicitly says the trailing errno annotations feed `smb2_error_map_table` generation elsewhere.
- Risks: this file is effectively protocol ABI data. Wrong numeric values, wrong endianness, duplicates, or stale errno comments would silently skew error handling across the stack. It is also easy to miss that many “warning/informational” statuses intentionally map to nonzero Linux errors.
- Study notes: the top bit layout comment is useful when decoding unknown values manually. There is one preserved spec typo (`STATUS_MCA_OCCURED`) and at least one repeated numeric FS firewall value (`STATUS_FWP_TOO_MANY_BOOTTIME_FILTERS` / `STATUS_FWP_TOO_MANY_CALLOUTS`) worth treating as spec-compatibility, not accidental cleanup.
