# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/remote.c

Source group: `group-000375-b5372dbde8e4`
Grouped report: `Docs/researches/groups/group-000375-b5372dbde8e4_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/remote.c`
- Purpose: builds a remote-test inferior with an intentionally large `.data` payload to stress GDB remote download/transfer handling for larger executables.
- Important symbols/config: `RANDOM_DATA_SIZE` is `1024` on 16-bit-`int` targets, otherwise `3 * 2048 * 8` (48 KiB); `BIG_RANDOM_DATA` gates inclusion of the long tail of `random_data`; `random_data` is a global `unsigned char[]` so the test data is byte-stable across endianness.
- Behavior: `main` computes the array length and prints the last byte as a simple runtime checksum/sentinel, letting the harness confirm the full object was transferred and initialized correctly.
- Dependencies/integration: depends only on libc headers plus `INT_MAX` from `<limits.h>`; comments explicitly say external checks must be updated if the data changes, so the array contents are test-contract data, not incidental payload.
- Risks: very brittle to manual edits because the raw byte table is externally coupled; reduced size on small targets lowers stress coverage; `<stdlib.h>` appears unused; the test validates only one observed byte at runtime, so deeper data validation likely lives in the surrounding harness.
