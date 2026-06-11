# Research: sources/bpf-next/net/ceph/buffer.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/buffer.c`
- Purpose: implements refcounted heap/kvmalloc-backed `ceph_buffer` allocation and decode support.
- Important symbols and deps: `ceph_buffer_new()` allocates the header plus `kvmalloc` data region, `ceph_buffer_release()` frees via `kvfree`, and `ceph_decode_buffer()` decodes length-prefixed buffers from Ceph wire data.
- Integration, risks, study notes: this utility underpins ticket blobs and other variable-length payloads; callers must obey kref ownership and treat decoded lengths as untrusted until `ceph_decode_need()` passes.
