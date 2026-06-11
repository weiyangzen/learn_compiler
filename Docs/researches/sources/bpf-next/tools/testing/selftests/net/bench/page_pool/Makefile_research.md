# Research: sources/bpf-next/tools/testing/selftests/net/bench/page_pool/Makefile

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/Makefile`
Out-of-tree kernel module Makefile for the page_pool benchmark. It sets `obj-m += bench_page_pool.o`, composes it from `bench_page_pool_simple.o` and `time_bench.o`, and dispatches to the kernel build tree via `make -C $(KDIR) M=$(...) modules`. Dependencies are a configured kernel build tree and module build environment; this is binary-tooling-relevant because it controls module object composition.
