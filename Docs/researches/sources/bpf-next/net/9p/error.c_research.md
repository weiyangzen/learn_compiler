# Research: sources/bpf-next/net/9p/error.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/error.c`
- Purpose: maps Plan 9 textual error strings to Linux errno values.
- Important symbols: `struct errormap`, static `errmap[]`, hash table `hash_errmap`, `p9_error_init()`, `p9_errstr2errno()`.
- Dependencies: jhash, hashtable APIs, 9P public constants.
- Integration role: non-`dotl` error replies are parsed in `client.c` and converted through this table.
- Risks: unknown server strings are logged and mapped to `ESERVERFAULT`. `p9_errstr2errno()` writes a NUL terminator at `errstr[len]`, so caller must ensure writable space beyond the received bytes.
- Study notes: initialization seeds a fixed hash table; there is no dynamic learning path despite the TODO comment.
