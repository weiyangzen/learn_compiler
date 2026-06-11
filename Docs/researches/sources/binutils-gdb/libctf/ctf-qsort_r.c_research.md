# Research: sources/binutils-gdb/libctf/ctf-qsort_r.c

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-qsort_r.c`
- Purpose: local `qsort_r` implementation imported from Gnulib/glibc, exposed as `ctf_qsort_r` outside libc builds.
- Important symbols/configuration:
  - Macro remap under `!_LIBC`: `_quicksort` becomes `ctf_qsort_r`.
  - Uses nonrecursive quicksort with explicit stack plus insertion sort for small partitions.
  - Comparator type: `compar_d_fn_t` taking an extra `void *arg`.
- Dependencies: `config.h`, libc `stdlib.h`/`string.h`, `ctf-decls.h`.
- Integration role:
  - Used by libctf code that needs stable access to a comparator-with-context sort API, e.g. dynhash sorted iteration and symbol index sorting.
- Risks / edge cases:
  - This is an unstable sort.
  - Large-item swaps are bytewise (`SWAP`), which is generic but not specialized for alignment/performance.
- Study notes:
  - The implementation follows the classic Bentley/McIlroy tuned quicksort pattern: median-of-three pivoting, bounded stack depth, insertion-sort finish.
