# Research: sources/bpf-next/tools/testing/selftests/futex/functional/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/Makefile`
Purpose: build rules for functional futex tests.

Important symbols/configuration: checks `libnuma >= 2.0.18`; sets large-feature CFLAGS (`-pthread`, 64-bit file/time ABI macros); links `-lpthread -lrt` and optionally `-lnuma`; enumerates all generated binaries and `run.sh`.

Dependencies: futex headers under `../include`, kselftest `lib.mk`, optional libnuma.

Integration role: central manifest of futex functional coverage.

Risks: NUMA-specific tests compile conditionally based on pkg-config, so coverage varies by build host.

Study notes: `-D_TIME_BITS=64` matters because futex time ABI selection in headers depends on it.
