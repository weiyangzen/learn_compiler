# Research: sources/binutils-gdb/libiberty/random.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/random.c`
- Purpose: standalone BSD-derived `random`/`srandom`/`initstate`/`setstate` implementation with selectable generator quality based on state size.
- Important symbols/configuration: generator types `TYPE_0..TYPE_4`, thresholds `BREAK_0..BREAK_4`, polynomial metadata arrays `degrees[]`/`seps[]`, default state table `randtbl`, global generator state (`state`, `fptr`, `rptr`, `rand_type`, `rand_deg`, `rand_sep`, `end_ptr`), and public functions `random`, `srandom`, `initstate`, `setstate`.
- Dependencies: only `errno`; the file carries its own `LONG_MAX`, `ULONG_MAX`, and `NULL` fallback definitions when not using the disabled standard-header branch.
- Integration role: libc-compat random-number facility for portability layers that cannot rely on the host C library exposing BSD `random` APIs.
- Risks: all state is global, so this is not thread-safe or reentrant. The algorithm is deterministic and not cryptographically secure. `initstate`/`setstate` rely on callers providing correctly sized and preserved buffers; corrupted state encodings lead to `EINVAL`.
- Study notes: small state (`<32` bytes) falls back to an LCG; larger state uses additive feedback with trinomials. The state header multiplexes generator type and rear-pointer offset into `state[-1]`, which is the key to understanding `setstate` persistence.
