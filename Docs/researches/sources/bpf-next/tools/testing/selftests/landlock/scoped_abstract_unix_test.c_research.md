# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_abstract_unix_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_abstract_unix_test.c`
- Purpose: validates Landlock scoped restrictions for abstract UNIX sockets across process hierarchies, inherited sockets, pathname-vs-abstract addressing, datagram reconnect rules, and audit output.
- Key symbols: `create_fs_domain()` creates a non-scoped comparison domain; `create_scoped_domain()` from `scoped_common.h` applies `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET`; fixtures model parent/child/grandchild and “outside socket” ownership scenarios.
- Configuration: imports `scoped_base_variants.h` and `scoped_multiple_domain_variants.h` for matrix expansion; `ABSTRACT_SOCKET_PATH_PREFIX` encodes expected audit hex for abstract addresses.
- Dependencies: UNIX stream/datagram sockets, `send_fd`/`recv_fd` helpers from `common.h`, audit helpers, and socket-address generation via `set_unix_address()`.
- Integration role: exercises the kernel’s distinction between process domain, socket origin, connection state, and address class; pathname and unnamed sockets are explicitly shown as outside abstract-scope restrictions.
- Risks/study notes: results depend on subtle kernel semantics: connected datagram sockets remain usable after scoping, pathname sockets stay allowed, and passed file descriptors preserve their original domain implications. The most informative tests are `socket_with_different_domain`, `scoped_pathname_sockets`, and `datagram_sockets`.
