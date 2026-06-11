# Research: sources/bpf-next/tools/testing/vsock/util.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/util.h`
- Purpose: shared declarations, enums, and transport metadata for vsock tools.
- Important symbols/config: transport enum generated via `KNOWN_TRANSPORTS(x)`, `transport_ksyms[]`, `TRANSPORTS_G2H/H2G/LOCAL`, `enum test_mode`, `struct test_opts`, `struct test_case`, utility prototypes.
- Dependencies: Linux bitops/kernel helpers and `linux/vm_sockets.h`.
- Integration role: central public API for the vsock tools subtree.
- Risks: enum generation depends on `__COUNTER__`, which is compiler-specific but supported in GCC/Clang.
- Study notes: `transport_ksyms[]` is key to understanding how transport autodetection in `util.c` maps to loaded kernel implementations.
