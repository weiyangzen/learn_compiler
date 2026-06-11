# Research: sources/bpf-next/tools/testing/selftests/net/bind_bhash.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bind_bhash.c`
Benchmark-style C helper that fills a bind-hash bucket with `SO_REUSEPORT` listeners, then times binding the same port on another address. Important symbols are `MAX_THREADS`, `MAX_CONNECTIONS`, `bind_socket()`, the thread `setup()` loader, and CLI args `<port> <ipv6|ipv4> <bind-addr>`. Dependencies are pthreads and loopback/local addressing. Risk: cleanup has a visible bug (`for (j = 0; i < MAX_THREADS; i++)`) so the nested close loop uses the wrong index variable and will misbehave; as research material this is more a stress probe than a polished benchmark.
