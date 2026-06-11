# Research: sources/bpf-next/arch/loongarch/include/asm/setup.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/setup.h`
- Purpose/keys: boot/exception setup declarations, vector storage, `set_handler()` APIs, relocatable-kernel relocation metadata, and `kaslr_offset()`.
- Deps/role: connects early boot, exception vector initialization, and relocatable/KASLR support.
- Risks/notes: exported symbols like `exception_handlers` and relocation boundaries are linker-coupled; bad offsets break boot very early.
