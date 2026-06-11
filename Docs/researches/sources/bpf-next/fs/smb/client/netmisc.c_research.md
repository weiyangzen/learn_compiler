# Research: sources/bpf-next/fs/smb/client/netmisc.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/netmisc.c`
- Purpose: network/address and timestamp conversion helpers, plus DOS-date decoding.
- Important symbols/config: `cifs_convert_address()`, `cifs_set_port()`, `cifs_NTtimeToUnix()`, `cifs_UnixTimeToNT()`, `cnvrtDosUnixTm()`.
- Dependencies: kernel IPv4/IPv6 parsers, endian helpers, and CIFS date/time wire structs.
- Integration role: shared utility layer for path connection setup and SMB/NTFS/DOS timestamp normalization used by metadata parsing elsewhere.
- Risks/study notes: `cifs_convert_address()` accepts IPv6 scope IDs after `%`; DOS time conversion has explicit bounds-clamping and special handling for the year 2100. The 32-bit division path in `cifs_NTtimeToUnix()` is easy to miss.
