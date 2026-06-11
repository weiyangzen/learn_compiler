# Research: sources/bpf-next/fs/configfs/file.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/configfs/file.c`
Purpose: implements regular and binary attribute file I/O for configfs. Important symbols: `struct configfs_buffer`, `configfs_{read,write}_iter`, binary counterparts, `__configfs_open_file()`, release paths, and helpers to create text/binary attribute dirents. Dependencies include fragment liveness checks (`frag_sem`/`frag_dead`), attribute callbacks (`show`, `store`, `read`, `write`), module refcounting on attribute owners, and VFS iter-based I/O. Integration role: bridges configfs item callbacks to file semantics; risks/study notes include the “whole-buffer” write model for text attrs, mutually exclusive read/write mode for binary attrs, release-time commit of binary writes, and `SIMPLE_ATTR_SIZE` fixed at 4096 for cross-arch stability.
