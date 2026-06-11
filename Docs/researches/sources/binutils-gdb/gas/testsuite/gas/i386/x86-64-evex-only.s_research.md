# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-only.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-only.s`
Purpose: regression test for instructions that should assemble without an explicit `{evex}` prefix when a memory operand already forces EVEX encoding.

Important symbols/configuration: `.text`, `_start`; small AT&T-only corpus covering `vpsrlw`, `vpsraw`, `vpsllw`, `vpsrad`, `vpsraq`, `vpsrldq`, `vpslldq`, `vpsrld`, `vpslld`, `vpsrlq`, `vpsllq`. `vpsraq` appears in register-register, memory-register, and register-source forms.

Dependencies: depends on GAS choosing EVEX automatically from operand form, especially for memory-source variants.

Integration role: narrow parser/encoding regression fixture for EVEX auto-selection logic.

Risks: no Intel-syntax mirror here, and only positive cases are shown. The comment indicates the intent is specific to prefix elision, so failures elsewhere could be hard to distinguish without companion expected-output files.

Study notes: this is a good minimal example of “operand shape implies EVEX.” Compare it mentally with files that force `{evex}` explicitly.
