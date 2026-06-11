# Research: sources/bpf-next/net/ceph/armor.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/armor.c`
- Purpose: provides Ceph’s simple PEM-style base64 armor/unarmor helpers for secret material and encoded keys.
- Important symbols and deps: `ceph_armor()` encodes with 64-character line wrapping and `=` padding; `ceph_unarmor()` decodes via `decode_bits()` and only explicitly skips newline characters.
- Integration, risks, study notes: used by key parsing in `crypto.c`; decoder rejects invalid characters and truncated quartets, but visible code only tolerates `\n` as whitespace, not broader PEM formatting. Check callers for buffer sizing because these routines do not allocate.
