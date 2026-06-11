# Research: sources/bpf-next/include/uapi/linux/posix_acl_xattr.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/posix_acl_xattr.h`
- Purpose/integration: binary xattr encoding for POSIX ACLs as exposed to userspace.
- Key symbols/deps: depends on `linux/types.h`; defines `POSIX_ACL_XATTR_VERSION`, `struct posix_acl_xattr_header`, and little-endian `struct posix_acl_xattr_entry` fields `e_tag`, `e_perm`, `e_id`.
- Risks/study notes: endianness is explicit (`__le16`, `__le32`), so parsers must not assume host order; `ACL_UNDEFINED_ID` is repeated here because this header stands alone for the serialized format.
