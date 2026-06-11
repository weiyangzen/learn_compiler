# Research: sources/bpf-next/net/mptcp/Makefile

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/Makefile`
- Purpose: build wiring for the MPTCP subsystem and optional satellite objects.
- Important symbols/config: `mptcp-y` aggregates the main subsystem objects into `mptcp.o`; `mptcp_diag.o` depends on `CONFIG_INET_MPTCP_DIAG`; KUnit test modules are `mptcp_crypto_test.o` and `mptcp_token_test.o`; `bpf.o` is built under `CONFIG_BPF_SYSCALL`.
- Integration role: shows the compilation boundaries and that most MPTCP code is a single aggregate object, while diagnostics/tests/BPF hooks are separate objects.
- Risks/study notes: object list gives a useful study map for subsystem layering; missing files here should not be inferred, but this list identifies where public hooks in the provided files likely connect.
