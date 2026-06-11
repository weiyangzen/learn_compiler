# Research: sources/binutils-gdb/gas/config/tc-bpf.h

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-bpf.h`
- Purpose: BPF target header connecting generic GAS behavior to the eBPF backend.
- Important symbols/configuration: target format switches between `elf64-bpfbe` and `elf64-bpfle` from `target_big_endian`; `DOUBLESLASH_LINE_COMMENTS`; `DIFF_EXPR_OK`; `md_single_noop_insn` is `"ja 0"` to match Linux verifier expectations; `md_parse_name` is overridden by `bpf_parse_name`; `TC_EQUAL_IN_INSN` delegates to BPF dialect-aware logic.
- Dependencies: depends on runtime `target_big_endian`, and functions from `tc-bpf.c` such as `bpf_parse_name`, `bpf_tc_equal_in_insn`, and `bpf_elf_final_processing`.
- Integration role: this header defines BPF’s object-format selection, parser hooks, symbol-name parsing override, and final ELF postprocessing hook.
- Risks: the explicit noop encoding requirement is ABI/tooling relevant; `md_parse_name` override is central to deferred-symbol parsing in pseudoc mode, so parser behavior depends on this hook being active.
- Study notes: use this header to identify the backend-specific hooks before tracing them in `tc-bpf.c`; it explains why BPF symbol parsing and `=` handling are customized.
