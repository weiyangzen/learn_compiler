# Research: sources/bpf-next/arch/mips/include/asm/paccess.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/paccess.h`
Purpose: protected memory/device access wrappers that catch instruction/data bus errors and convert them to `-EFAULT`. Important symbols: `get_dbe`, `put_dbe`, the `__get_dbe_*`/`__put_dbe_*` inline-asm machinery, exception handlers `handle_ibe`/`handle_dbe`, and `search_dbe_table()`.

Dependencies/integration: depends on `linux/errno.h`, build-time 32/64-bit choice of `__PA_ADDR`, and MIPS exception table sections (`__dbe_table`, `.fixup`). Risks/study notes: only sizes 1/2/4/8 are supported, behavior relies on toolchain/assembler section semantics, and these helpers are for potentially faulting MMIO/memory paths.
