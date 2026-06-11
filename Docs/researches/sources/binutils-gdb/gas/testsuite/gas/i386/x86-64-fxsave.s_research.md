# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fxsave.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fxsave.s`
Purpose: acceptance test for `fxsave`/`fxrstor` and their `64` suffixed forms with 64-bit addressing.

Important symbols/configuration: `.text`, label `foo`, AT&T and Intel syntax halves. It exercises plain base, base+index, and extended-register addressing with `rax`, `r8`, `r15`.

Dependencies: depends on GAS support for the legacy x87/SSE state-save mnemonics in 64-bit mode and correct encoding of the `64` suffixed variants.

Integration role: focused address-form regression for FXSAVE/FXRSTOR family parsing.

Risks: only memory forms are tested, which is appropriate for the instructions but offers little variation beyond address encoding. Intel syntax omits some `r8+r15` cases for `fxsave64`, so symmetry is not perfect.

Study notes: this is mostly about address encoding, not semantics. It is a good reminder that the `64` suffix is explicit source syntax in GAS.
