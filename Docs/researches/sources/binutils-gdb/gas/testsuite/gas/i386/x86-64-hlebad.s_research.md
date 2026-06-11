# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-hlebad.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-hlebad.s`
Purpose: negative companion to `x86-64-hle.s`, checking unsupported HLE placements. Important items: HLE on register destinations, non-lockable forms, reversed operand directions, bad `btc*`, `dec*`, `cmpxchg8bq`, and mirrored Intel syntax block. Integration role: assembler error-path coverage for HLE legality checks. Risks/study notes: many cases differ only by one operand class, so this file is mainly about semantic validity, not opcode variety.
