# Research: sources/bpf-next/tools/testing/vsock/Makefile

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vsock/Makefile`
- Purpose: builds the vsock test binaries `vsock_test`, `vsock_diag_test`, `vsock_perf`, and `vsock_uring_test`.
- Important symbols/config: shared `CFLAGS` include local, `tools/include`, and `usr/include`; `vsock_test` links `-lpthread`, `vsock_uring_test` links `-luring`; dependency files generated via `-MMD`.
- Dependencies: depends on common objects `timeout.o`, `control.o`, `util.o`, and optional zerocopy helpers.
- Integration role: defines how the vsock test suite is assembled and installed under `VSOCK_INSTALL_PATH`.
- Risks: hardcoded include paths assume kernel tools tree layout; installation is gated on `VSOCK_INSTALL_PATH`.
- Study notes: build graph makes `util.c`, `control.c`, and `timeout.c` the shared substrate for all vsock executables.
