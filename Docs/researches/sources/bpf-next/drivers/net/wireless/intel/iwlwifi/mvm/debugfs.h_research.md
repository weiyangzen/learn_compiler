# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.h

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.h`
- Purpose: macro layer for generating debugfs `file_operations` and write wrappers across MVM-wide, VIF, and link-sta handlers.
- Important symbols: `MVM_DEBUGFS_READ_FILE_OPS`, `MVM_DEBUGFS_WRITE_WRAPPER`, `_MVM_DEBUGFS_READ_WRITE_FILE_OPS`, `_MVM_DEBUGFS_WRITE_FILE_OPS`.
- Dependencies: assumes handler naming conventions like `iwl_dbgfs_<name>_read/write` and Linux debugfs/simple file ops.
- Integration role: removes boilerplate and standardizes copy-from-user buffering for the debugfs implementations in `debugfs.c` and `debugfs-vif.c`.
- Risks/study notes: buffer sizes are compile-time macro arguments, so truncation behavior is defined by each call site; when reading debugfs code, expand these macros mentally to understand actual file ops and wrapper argument types.
