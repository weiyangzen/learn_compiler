# Research: sources/bpf-next/tools/testing/selftests/filesystems/fat/rename_exchange.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fat/rename_exchange.c`
Purpose: tiny helper that calls `renameat2(..., RENAME_EXCHANGE)` to atomically swap two paths.

Important symbols/configuration: `print_usage()`, `main()` expecting exactly two arguments, and direct `renameat2()` call.

Dependencies/integration: used by `run_fat_tests.sh` against a loop-mounted VFAT image to probe filesystem support for exchange rename semantics.

Risks/study notes: intentionally minimal; no fallback if libc lacks `renameat2()` wrapper, so build/runtime assumes modern enough libc headers.
