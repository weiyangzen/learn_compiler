# Research: sources/bpf-next/include/uapi/linux/acct.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/acct.h`
- Purpose: BSD-style process accounting record formats shared with kernel accounting logs.
- Important symbols/configuration: compressed time/resource types `comp_t` and `comp2_t`; record layouts `struct acct` and `struct acct_v3`; flags `AFORK`, `ASU`, `ACORE`, `AXSIG`, etc.; `ACCT_BYTEORDER`, `ACCT_VERSION`, `AHZ`.
- Dependencies/integration: includes arch byte order and timing constants; consumed by both kernel accounting code and userland parsers of accounting files.
- Risks: historical compatibility quirks (`ac_uid16`, `ac_gid16`, m68k padding exception); mixed representation for elapsed time in `acct_v3` (`float` in userspace, `__u32` in kernel build); endianness marker must be honored by tooling.
- Study notes: focus on file-format stability and old/new record-version differences when writing parsers.
