# Research: sources/bpf-next/fs/afs/protocol_afs.h

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/protocol_afs.h`
- Purpose: small protocol constants header for AFS3 fileserver capabilities.
- Important symbols/configuration: `AFSCAPABILITIESMAX` and capability bits like `AFS3_VICED_CAPABILITY_ERRORTRANS`, `64BITFILES`, `WRITELOCKACL`, `SANEACLS`.
- Dependencies: none beyond consumers that parse capability replies.
- Integration role: capability negotiation constants used when probing or interpreting fileserver support.
- Risks: this header is minimal; behavior depends on callers correctly interpreting deprecated or advisory flags.
- Study notes: compare with `protocol_yfs.h` capability bits to see overlap between AFS and YFS server feature detection.
