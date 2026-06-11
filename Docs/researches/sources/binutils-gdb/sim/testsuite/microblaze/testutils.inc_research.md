# Research: sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc`
- Purpose: MicroBlaze system-call and pass/fail/start macros.
- Important symbols/configuration: `system_call` uses `brki r14, 8`; `write` macro passes args in `r5-r7`; `exit` uses `addi r3` then `bri 0`.
- Dependencies/integration: included by MicroBlaze tests; assumes libgloss/Linux-like syscall numbering.
- Risks: `exit` bypasses `system_call`, so it depends on simulator-specific “branch to zero terminates” behavior rather than OS ABI.
- Study notes: distinct from the others because it exposes a reusable `write` macro.
