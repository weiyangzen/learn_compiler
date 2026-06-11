# Research: sources/bpf-next/include/uapi/linux/capability.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/capability.h`
Canonical Linux capabilities UAPI, covering userspace capability set exchange, VFS file-capability xattr formats, and the numeric capability namespace itself. Important symbols include capability version tags and widths, `__user_cap_header_struct`, `__user_cap_data_struct`, `vfs_cap_data`/`vfs_ns_cap_data`, revision/xattr size constants, all `CAP_*` numbers up through `CAP_CHECKPOINT_RESTORE`, plus helper macros `cap_valid`, `CAP_TO_INDEX`, and `CAP_TO_MASK`. It depends on `linux/types.h` and serves as the ABI bridge for `capget/capset`, libcap, filesystem xattrs, and policy code that needs stable numeric capability IDs. Main risks are versioned layout handling and endian-sensitive xattr parsing (`__le32` fields), especially when mixing older user libraries or interpreting VFS capability revisions.
