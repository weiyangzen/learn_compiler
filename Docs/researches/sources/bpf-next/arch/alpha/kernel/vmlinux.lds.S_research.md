# Research: sources/bpf-next/arch/alpha/kernel/vmlinux.lds.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/vmlinux.lds.S`
- Purpose: Alpha linker script defining kernel load address, segment layout, init/discard sections, debug sections, and ELF output metadata.
- Important symbols/config: `OUTPUT_FORMAT("elf64-alpha")`, `OUTPUT_ARCH(alpha)`, `ENTRY(__start)`; start address depends on `CONFIG_ALPHA_LEGACY_START_ADDRESS`; aligns init end to `THREAD_SIZE`; emits `swapper_pg_dir = SWAPPER_PGD`.
- Dependencies/integration/risk: includes generic linker-script helpers plus Alpha page/thread/cache headers; binary layout is ABI/tooling sensitive, especially load base, note/PT_LOAD headers, and init-data alignment semantics.
