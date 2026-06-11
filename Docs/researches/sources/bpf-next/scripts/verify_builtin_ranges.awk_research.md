# Research: sources/bpf-next/scripts/verify_builtin_ranges.awk

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/verify_builtin_ranges.awk`
- Purpose: cross-checks built-in module address range metadata against `System.map`, `modules.builtin`, and linker maps to verify symbol-to-module attribution.
- Important symbols: `get_module_info()` extracts module ownership from `.cmd` files and caches it; `addr2val()` trims high address bits to avoid overflow; multi-pass `ARGIND` logic loads ranges, annotates `System.map`, learns module names, then compares object/symbol provenance from `vmlinux.map` and optionally `vmlinux.o.map`.
- Dependencies/integration: requires gawk, linker map formats from GNU ld or LLVM lld, `.cmd` build artifacts, and the built-in module metadata files named in the usage comment.
- Risks/study notes: format-sensitive and stateful; small changes in linker map syntax or build artifacts can break matching. Failure messaging explicitly assumes out-of-tree `O=` builds are common and must be run from the object dir.
