# Research: sources/bpf-next/arch/powerpc/xmon/nonstdio.c

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/xmon/nonstdio.c`
- Purpose: tiny stdio-like layer for xmon built on `udbg` console hooks, with optional pagination and line-buffered input editing.
- Important symbols/config: pagination state (`paginating`, `paginate_skipping`, `paginate_lpp`, `paginate_pos`), line buffer `line[256]`, core helpers `xmon_write()`, `xmon_getchar()`, `xmon_printf()`.
- Dependencies: `udbg_getc`, `udbg_write`, `vsnprintf`, `pr_cont`. Input editing understands backspace and Ctrl-U.
- Integration role: provides the console I/O substrate for xmon’s debugger-style UI and for the disassembler’s `printf` calls.
- Risks: static global state makes it non-reentrant. The fallback to `pr_cont()` is marked “dangerous”; if `udbg` hooks are absent, output semantics may be weak in crash/debug contexts.
- Study notes: `xmon_write()` is the main behavior point; pagination occurs only when enabled and only on newline boundaries.
