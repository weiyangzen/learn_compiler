# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.h

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_xsk.h`
- Purpose: shared definitions for the XSK selftest harness, including constants, core structs, helper inlines, and the manifest of available tests.
- Important symbols/config: `enum test_mode`, `struct xsk_socket_info`, `struct xsk_umem_info`, `struct ifobject`, `struct pkt`, `struct pkt_stream`, and `struct test_spec`. Constants like `DEFAULT_PKT_CNT`, `DEFAULT_UMEM_BUFFERS`, `SOCK_RECONF_CTR`, and ring/frame sizes shape most test defaults.
- Dependencies: `<linux/if_xdp.h>`, `<linux/ethtool.h>`, local `xsk.h`, and kselftest macros via `../kselftest.h`.
- Integration role: defines the contract between `test_xsk.c` and the rest of the selftest suite. The static `tests[]` and `ci_skip_tests[]` arrays are the high-level inventory of supported and CI-skipped scenarios.
- Risks: ownership/lifetime is implicit in pointer-heavy structs (`ifobject`, `pkt_stream`, `xsk_socket_info`), so callers must follow the reset/restore conventions carefully. `read_procfs_val()` silently returns `0` on read/open failure, which can blur “missing” vs. “real zero”.
- Study notes: read this file first to understand the test data model and the meaning of each per-interface flag before diving into the large implementation file.
