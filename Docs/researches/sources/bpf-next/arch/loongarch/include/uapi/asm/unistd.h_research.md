# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/unistd.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/unistd.h`
- Purpose/keys: selects 32-bit or 64-bit generated syscall table based on `__BITS_PER_LONG`.
- Deps/role: top-level userspace syscall-number include.
- Risks/notes: simple dispatch header, but central to ABI.
