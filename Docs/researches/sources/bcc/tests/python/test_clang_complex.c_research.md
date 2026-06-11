# Research: sources/bcc/tests/python/test_clang_complex.c

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_clang_complex.c`
- Purpose: nontrivial socket/classifier test program used by `test_clang.py::test_complex` to stress parsing and codegen on realistic packet-processing control flow.
- Important symbols/configuration: multiple maps (`fwd_map`, `config_map`, `macaddr_map`, `slave_map`); `handle_packet(struct __sk_buff *skb)`; layered parsing via `cursor_advance`; `goto`-based protocol dispatch; checksum helpers `incr_cksum_l3/l4`.
- Dependencies: `<bcc/proto.h>` for protocol structs/macros and helper wrappers; BCC map macros; TC-style `__sk_buff` context.
- Integration role: validates that BCC can compile a larger program with bitfields, map lookups/updates, packet header mutation, nested protocol parsing, and mixed RX/TX logic.
- Risks: assumes BCC packet helper abstractions and mutable packet headers remain supported. Control flow is dense; verifier behavior or header layout changes could break it.
- Study notes: good reference for classic BCC packet-parsing style before CO-RE. The program doubles as a coverage test for parser rewrites around labels, gotos, and map value copies.
