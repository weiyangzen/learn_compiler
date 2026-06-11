# Research: sources/bpf-next/fs/isofs/rock.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/rock.c`
Purpose: parses Rock Ridge / SUSP metadata for alternate names, POSIX attributes, symlinks, relocation, timestamps, devices, and optional zisofs metadata. Important symbols: `struct rock_state`, `check_sp()`, `rock_continue()`, `rock_check_overflow()`, `get_rock_ridge_filename()`, `parse_rock_ridge_inode_internal()`, `parse_rock_ridge_inode()`, `rock_ridge_symlink_read_folio()`. Dependencies/integration: consumes structures from `rock.h`, updates VFS inode fields, may follow `CL` relocation through `isofs_iget_reloc()`, and enables `isofs_file_compressed` under `CONFIG_ZISOFS`. Risks/study notes: continuation entries are bounded by `RR_MAX_CE_ENTRIES` to avoid loops; parser deliberately ignores some malformed RR data instead of hiding files, but serious overflow/corruption paths return `-EIO`.
