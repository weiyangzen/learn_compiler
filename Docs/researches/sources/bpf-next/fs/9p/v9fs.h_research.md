# Research: sources/bpf-next/fs/9p/v9fs.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/v9fs.h`
- Purpose: primary shared definitions for 9P session flags, cache modes, `struct v9fs_session_info`, and `struct v9fs_inode`.
- Dependencies/integration: included across all 9P implementation files; also provides many small policy helpers (`v9fs_proto_dotl`, `v9fs_inode2v9ses`, inode-from-fid wrappers). Study note: flag layout is important because multiple code paths mask and reinterpret access/cache/ACL bits.
