# Research: sources/bpf-next/include/linux/sram.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/sram.h`
- Purpose / key symbols / deps: tiny generic SRAM exec-copy API. Declares `sram_exec_copy()` when `CONFIG_SRAM_EXEC`, otherwise provides a stub returning `NULL`.
- Integration / risks / study notes: callers must be config-aware and treat `NULL` as “feature unavailable.” The API surface suggests executable SRAM relocation/copy support backed by a `gen_pool`, but behavior is otherwise external.
