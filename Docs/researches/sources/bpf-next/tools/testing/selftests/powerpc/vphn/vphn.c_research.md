# Research: sources/bpf-next/tools/testing/selftests/powerpc/vphn/vphn.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/vphn/vphn.c`
Purpose: implements unpacking of hypervisor-provided VPHN associativity streams from packed mixed-width fields into `ibm,associativity`-style be32 cells. Important symbols: `vphn_unpack_associativity()`, `VPHN_FIELD_UNUSED`, `VPHN_FIELD_MSB`, and optional kernel-only `hcall_vphn()`. Integration role: shared logic that can be used both in kernel context and by the userspace selftest. Risks/study notes: 32-bit values are formed from a 15-bit high field plus the next 16-bit field; the terminator is `0xffff`, so all-ones low halves must not be mistaken for terminators.
