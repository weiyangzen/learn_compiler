# Research: sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib1.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/urandom_read_lib1.c`
- Purpose: shared-library side of the urandom USDT/versioning test, providing a semaphore-backed USDT and multiple symbol versions.
- Important symbols/config: `_SDT_HAS_SEMAPHORES`, `.probes` semaphore symbol `urandlib_read_with_sema_semaphore`, `urandlib_read_with_sema()`, versioned `urandlib_api_v1`/`urandlib_api_v2`, and dual-version `urandlib_api_sameoffset`.
- Dependencies/integration: uses `sdt.h` and libbpf internal macros `COMPAT_VERSION`/`DEFAULT_VERSION`; linked as a shared object consumed by `urandom_read`.
- Risks: symbol version resolution and “same offset” behavior are linker/ELF specific. Tests likely depend on both versioned aliases and probe note emission being stable.
- Study notes: this file is mainly ABI surface for tracing/version attach tests.
