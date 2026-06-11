# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/diag_uid.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/diag_uid.c`
Tests `NETLINK_SOCK_DIAG` UNIX socket diagnostics returning `UNIX_DIAG_UID`. The fixture creates one UNIX stream socket, captures its inode and `SO_COOKIE`, then `send_request()` issues a `SOCK_DIAG_BY_FAMILY` query and `render_response()` asserts `UNIX_DIAG_UID == getuid()`. Dependencies are sock_diag/unix_diag rtnetlink APIs and kselftest variants, including a `CLONE_NEWUSER` case to verify behavior under user namespaces. Risk is mostly in assuming a single response message and exact attr layout; it is a focused ABI test for uid reporting, not a broad diag dump validator.
