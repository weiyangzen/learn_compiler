# Research: sources/bpf-next/fs/coda/file.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/file.c`
Purpose: Coda regular-file operations, forwarding I/O to a host/container file returned by Venus while keeping Coda inode state coherent.
Key symbols: read/write/splice wrappers with `venus_access_intent`, mmap trampoline via `coda_vm_ops`, `coda_open`, `coda_release`, and `coda_fsync`.
Dependencies/integration: uses `coda_file_info.cfi_container` as the backing file, private mmap refcounting against `coda_inode_info.c_mapcount`, and Venus open/close/fsync/access-intent RPCs.
Risks/study notes: mmap is the trickiest part: it temporarily redirects `f_mapping`, tracks shared host mappings, and wraps host `vm_ops` to release the Coda file later. Write path manually mirrors size/blocks/mtime into the Coda inode after container writes, so coherence depends on that forwarding path being used consistently.
