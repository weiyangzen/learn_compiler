# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_common.h

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/crypto_common.h`
Purpose: shared crypto-kfunc declarations plus single-slot kptr map management. Important symbols are the `__ksym` declarations for create/acquire/release/encrypt/decrypt, map `__crypto_ctx_map`, struct `__crypto_ctx_value`, and helpers `crypto_ctx_value_lookup()`/`crypto_ctx_insert()`; integration role is identical to `cpumask_common.h` but for crypto contexts, with refcount correctness and map-slot replacement semantics as the main study points.
