# Research: sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.h`
- Purpose: public declarations for zerocopy test entrypoints used by `vsock_test`.
- Important symbols: client/server function prototypes for normal zerocopy, empty errqueue, and corruption tests.
- Dependencies: `util.h`.
- Integration role: keeps the big main test driver split across files.
- Study notes: only exposes test entrypoints, not helper internals.
