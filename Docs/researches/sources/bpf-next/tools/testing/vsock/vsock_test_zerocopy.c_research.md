# Research: sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/vsock_test_zerocopy.c`
- Purpose: focused MSG_ZEROCOPY feature tests for vsock, including fallback cases, invalid iovecs, empty errqueue handling, and a corruption regression test.
- Important symbols: `struct vsock_test_data`, `test_data_array[]`, `test_client()/test_server()`, stream/seqpacket wrappers, `test_stream_msgzcopy_empty_errq_*`, `test_stream_msgzcopy_mangle_*`.
- Dependencies: utility layer for iovec allocation/hash comparison, control channel for peer verification, errqueue completion helper.
- Integration role: modular sub-suite plugged into `vsock_test`.
- Risks: test expectations depend on peer buffer sizing and zerocopy fallback semantics; some cases are stream-only because seqpacket returns `EMSGSIZE`.
- Study notes: the table-driven design documents which payload layouts should stay zerocopied versus fall back to copy, making it a compact spec for userspace-visible zerocopy behavior.
