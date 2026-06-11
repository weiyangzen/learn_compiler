# Research: sources/bpf-next/tools/testing/selftests/powerpc/vphn/test-vphn.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/vphn/test-vphn.c`
Purpose: table-driven userspace test for `vphn_unpack_associativity()`. It includes `vphn.c` directly, defines many packed-input/expected-output cases for mixed 16-bit and 32-bit fields, and reports via `subunit`. Dependencies: byte-swap helpers, `utils.h`, and `subunit.h`. Integration role: validates the unpacking algorithm independently of real hypervisor calls. Risks/study notes: because it includes the implementation directly, this is closer to white-box unit testing than black-box harnessing.
