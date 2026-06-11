# Research: sources/bpf-next/tools/lib/cmdline.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/cmdline.c`
- Purpose: utility parser for kernel-style memory-size strings.
- Important symbols: `memparse()`.
- Dependencies: `strtoll` plus local `fallthrough` attribute shim.
- Integration role: shared tools-side clone of kernel helper for parsing strings like `"128M"` or `"2G"`.
- Risks/study notes: shifts cumulatively from suffix case labels, so supported units are binary multiples; behavior is unsigned-returning but parses via signed `strtoll`.
