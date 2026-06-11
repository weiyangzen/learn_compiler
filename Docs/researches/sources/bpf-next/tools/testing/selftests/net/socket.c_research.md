# Research: sources/bpf-next/tools/testing/selftests/net/socket.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/socket.c`
- Purpose: compact negative/positive coverage for `socket(domain, type, protocol)` argument handling.
- Important symbols/configuration: `socket_testcase` describes domain/type/protocol, expected result, and whether `EAFNOSUPPORT` is acceptable; `tests[]` covers `AF_MAX` invalidity and common TCP/UDP pairings; `run_tests()` compares actual errno strings against expected ones.
- Dependencies/integration: uses `kselftest.h` only for `ARRAY_SIZE`; standalone exit status signals pass/fail.
- Risks/study notes: accepts `EAFNOSUPPORT` for some otherwise valid cases to handle kernels built without a protocol family; diagnostic on unexpected success uses `errno` after `close()`, which is not very meaningful but only affects the message.
