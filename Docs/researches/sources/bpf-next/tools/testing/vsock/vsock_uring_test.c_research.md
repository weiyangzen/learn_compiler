# Research: sources/bpf-next/tools/testing/vsock/vsock_uring_test.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/vsock_uring_test.c`
- Purpose: io_uring-based vsock transmission tests, with and without zerocopy sendmsg.
- Important symbols: `struct vsock_io_uring_test`, `test_data_array[]`, `vsock_io_uring_client()`, `vsock_io_uring_server()`, and four wrappers for normal vs zerocopy send.
- Dependencies: `liburing`, shared vsock harness, `enable_so_zerocopy_check()`, iovec allocation/hash helpers.
- Integration role: validates that io_uring data-path integration works with AF_VSOCK and with MSG_ZEROCOPY.
- Risks: the server loop uses `iov.iov_len = data_len` rather than remaining length, relying on kernel short-read semantics rather than bounding reads tightly.
- Study notes: unlike the plain zerocopy tests, this file does not inspect the error queue; success is inferred from completion and end-to-end payload hash.
