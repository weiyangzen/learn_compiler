# Research: sources/bpf-next/arch/m68k/include/asm/adb_iop.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/adb_iop.h`
- Defines the ADB-over-IOP protocol constants for Macintosh systems using an IOP channel, plus the packed `struct adb_iopmsg` message layout.
- Dependencies are implicit: it uses `IOP_NUM_ISM` and `__u8` from other headers. Integration role is transport ABI between ADB code and IOP firmware; study note is that command/flag values are protocol-facing, not generic Linux ADB enums.
