# Research: sources/bpf-next/tools/objtool/disas.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/disas.c`
- Purpose: Objtool disassembly and annotated-printing layer, including side-by-side rendering of alternatives.
- Important symbols: `struct disas_context`, `disas_context_create()`, `disas_insn()`, `disas_print_insn()`, `disas_alt()`, `disas_funcs()`, `disas_warned_funcs()`, `disas_alt_name()`.
- Dependencies: BFD/libopcodes APIs, arch hook `arch_disas_info_init()`, ELF/reloc/symbol lookup helpers, alternative metadata from `check.c`.
- Integration role: Converts validated instruction streams and alternatives into human-readable diagnostics and `--disas` output.
- Risks: Fixed limits `DISAS_ALT_MAX` and `DISAS_ALT_INSN_MAX` can truncate complex alternatives. Address pretty-printing relies on relocation heuristics and may degrade for odd local references.
- Study notes: Alternative rendering is sophisticated: it can disassemble replacement code at original addresses and remap intra-alternative references back onto original flow for readability.
