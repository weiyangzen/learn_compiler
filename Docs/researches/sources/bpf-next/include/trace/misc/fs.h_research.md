# Research: sources/bpf-next/include/trace/misc/fs.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/misc/fs.h`
- Purpose: helper macros for filesystem tracepoints to print common enums and flag sets consistently.
- Important symbols/config: provides symbolic printers for dirent types, open flags, `fmode`, `fcntl` commands/lock types, lookup flags, inode attribute-valid bits, and `statx` masks; `CONFIG_64BIT` changes the `fcntl` command table.
- Dependencies/integration: intended for inclusion by other trace headers, not standalone tracepoint definition.
- Risks/study notes: since these are macro helpers, ABI stability comes from the consuming tracepoints’ printed formats and the underlying constant values.
