# Research: sources/bpf-next/crypto/jitterentropy.h

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/jitterentropy.h`
- Purpose: shared interface between the standalone jitterentropy core, kernel wrapper, and optional test interface.
- Important symbols: declares allocation/time/hash hooks, `jent_entropy_init()`, `jent_read_entropy()`, collector alloc/free, and conditional test-interface exports guarded by `CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE`.
- Dependencies/integration: this header is the contract tying `jitterentropy.c`, `jitterentropy-kcapi.c`, and `jitterentropy-testing.c` together.
- Risks/study notes: the conditional inline stubs for test support mean the core can always call test hooks without extra `#ifdef` clutter.
