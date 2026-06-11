# Research: sources/binutils-gdb/libctf/ctf-sha1.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/ctf-sha1.c`
- Tiny adapter layer that finalizes a SHA-1 context and formats the digest as lowercase hex for libctf callers.
- `ctf_sha1_fini()` uses `sha1_finish_ctx()` into an aligned temporary buffer, writes `CTF_SHA1_SIZE-1` hex chars plus NUL, and returns `NULL` if no output buffer is supplied. Dependency surface is just `ctf-sha1.h`/underlying `sha1.h`; study note: this file does formatting only, not hashing policy.
