# Research: sources/bpf-next/include/uapi/linux/posix_acl.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/posix_acl.h`
- Purpose/integration: compact constant-only UAPI for POSIX ACL tag, type, permission, and undefined-ID values.
- Key symbols/deps: defines `ACL_TYPE_ACCESS`, `ACL_USER_OBJ`, `ACL_GROUP`, `ACL_MASK`, `ACL_READ/WRITE/EXECUTE`, and `ACL_UNDEFINED_ID`.
- Risks/study notes: there are no structs here; on-disk/xattr binary layout lives separately in `posix_acl_xattr.h`, so this file is semantic labeling rather than serialization.
