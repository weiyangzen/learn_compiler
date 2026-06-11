# Research: sources/bpf-next/arch/arm/lib/io-writesb.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/io-writesb.S`
Implements `__raw_writesb`, writing a RAM byte stream to a byte-wide MMIO port, with alignment fixups and 16-byte burst expansion via the `outword` macro. Like the read counterpart, it repeatedly stores to the same MMIO address.
