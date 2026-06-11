# Research: sources/bpf-next/arch/mips/boot/tools/relocs_main.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/boot/tools/relocs_main.c`
- Purpose: CLI front-end for the `relocs` host tool.
- Important symbols: `die()` prints to stderr and exits; `usage()` advertises `--reloc-info|--text|--bin|--keep`; `main()` parses flags, opens `vmlinux` read/write, sniffs `EI_CLASS`, and dispatches to `process_32()` or `process_64()`.
- Dependencies/integration: depends on `relocs.h` and the two width-specific backends; mutates the input ELF unless `--keep` is used.
- Risks/study notes: any non-64-bit ELF is routed to the 32-bit handler without extra machine-class probing here; file is opened `r+`, so default behavior is destructive.
