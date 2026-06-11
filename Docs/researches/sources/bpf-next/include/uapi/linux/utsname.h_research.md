# Research: sources/bpf-next/include/uapi/linux/utsname.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/utsname.h`
Purpose: exports historical and current UTS name layouts for uname-like system identity data.

- Important symbols: `__OLD_UTS_LEN` = 8, `__NEW_UTS_LEN` = 64; structs `oldold_utsname`, `old_utsname`, `new_utsname`.
- Dependencies: none beyond standard preprocessing.
- Integration role: preserves multiple ABI generations; `new_utsname` adds `domainname` and uses the modern 64-character fixed field size.
- Risks: fixed-size char arrays imply truncation and NUL-termination discipline matter; code must choose the correct historical struct when targeting old ABIs.
- Study notes: this file is entirely about ABI continuity, not behavior.
