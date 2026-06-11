# Research: sources/bpf-next/lib/tests/scanf_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/scanf_kunit.c`
- Purpose: tests `vsscanf` numeric parsing, field widths, delimiters, prefix edge cases, and `simple_strto*` helpers.
- Important symbols: generic driver `_test()`, numeric validators `check_{ull,ll,ulong,long,uint,int,ushort,short,uchar,char}`, deterministic pseudo-random helpers using `struct rnd_state`, and delimiter parameterization via `KUNIT_ARRAY_PARAM`.
- Dependencies/config: KUnit, `linux/prandom.h`, `linux/overflow.h`, string helpers, and heap buffers allocated in suite init.
- Integration role: exercises scalar scans across signed/unsigned sizes and bases, lists of eight numbers with delimiter and width variations, contiguous slicing by width, tricky `-`/`0x` prefix overflow cases, and `simple_strtoull/strtoll/strtoul/strtol`.
- Risks/study notes: coverage is numeric-centric only; random-value tests are deterministic because the PRNG state is explicitly seeded, which is good for reproducibility.
