# Research: sources/bpf-next/tools/objtool/objtool.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/objtool.c`
- Purpose: main entrypoint and minimal session bootstrap for objtool.
- Important symbols: singleton `static struct objtool_file file`, `objtool_open_read()`, `objtool_pv_add()`, `top_level_dir()`, `main()`.
- Dependencies: subcmd exec/pager, objtool builtin/warn interfaces, ELF loader.
- Integration role: enforces one-open-file-at-a-time model, initializes per-file lists/hashes, routes `objtool klp ...` vs generic builtin dispatch, and installs signal handling.
- Risks/study notes: singleton `file` makes the process intentionally non-reentrant for multiple simultaneous objects; `top_level_dir()` infers kernel-tree root from `/proc/self/exe` layout.
