# Research: sources/bpf-next/fs/smb/common/smbglob.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/common/smbglob.h`
- Purpose: shared SMB protocol-version capability descriptor and a few protocol framing helpers/constants.
- Important symbols: `struct smb_version_values`, `get_rfc1002_len()`, `inc_rfc1001_len()`, SMB version string macros, `CIFS_DEFAULT_IOSIZE`, `MAX_CIFS_SMALL_BUFFER_SIZE`.
- Dependencies: endian helpers for RFC1002 length field (`be32_to_cpu`, `be32_add_cpu`) and kernel scalar types.
- Integration role: lets dialect-specific code publish limits, header sizes, lock op codes, capability bits, signing settings, and create-context sizes through one struct.
- Risks: RFC1002 helpers assume the first 4 bytes are a big-endian length field with the top byte masked out; passing arbitrary buffers would corrupt state. `struct smb_version_values` is a high-impact contract because many subsystems likely read sizing and capability fields from it.
- Study notes: `header_size` vs `max_header_size`, and the multiple `create_*_size` fields, indicate this struct is used to parameterize dialect-specific request/response construction.
