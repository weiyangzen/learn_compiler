# Research: sources/bpf-next/include/linux/exportfs.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/exportfs.h`
NFS/exportfs file-handle interface. It defines the handle/fid taxonomy (`enum fid_type`), `struct fid`, path-resolution flags/context, file-handle flags, and the main `struct export_operations` callback contract for encode/decode/name/parent/metadata/open/permission/block-mapping. Integration spans NFS server export, `name_to_handle_at()` / `open_by_handle_at()`, and generic filesystem helpers like `generic_encode_ino32_fh()`. Dependencies are VFS path/inode/dentry/iomap types. Risks are correctness and security: encodable vs decodable vs connectable handle distinctions matter, and the inline helpers deliberately reject filesystems with custom `->open()` or `->permission()` from NFS export because nfsd would not honor them.
