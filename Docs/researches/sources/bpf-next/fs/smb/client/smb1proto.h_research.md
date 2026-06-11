# Research: sources/bpf-next/fs/smb/client/smb1proto.h

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1proto.h`
- Purpose: SMB1 internal interface header exposing function prototypes, helper inlines, and protocol-global objects, gated by `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.
- Important symbols: large prototype set for `cifssmb.c`/transport/session helpers, exported `smb1_operations` and `smb1_values`, byte-count helpers `BCC`, `get_bcc`, `put_bcc`, MID helpers `get_mid` and `compare_mid`.
- Dependencies: CIFS global types, `smb2pdu.h` for shared structs, many implementation units listed in comments.
- Integration role: internal contract tying SMB1 source files together and presenting the protocol backend to shared CIFS code.
- Risks: build-time gating means callers must tolerate SMB1 being absent; low-level pointer helpers assume valid SMB1 header layout and alignment discipline.
- Study notes: this is the quickest map of SMB1 implementation surface and file ownership.
