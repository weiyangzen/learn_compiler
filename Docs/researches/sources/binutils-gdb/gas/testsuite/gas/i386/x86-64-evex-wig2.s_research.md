# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig2.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig2.s`
Purpose: targeted regression for non-WIG EVEX instructions when assembler option `-mevexwig=1` is enabled.

Important symbols/configuration: tiny `.text`/`_start` fixture with `vcvtsi2ss`, `vcvtsi2sd`, `vcvtusi2ss`, `vcvtusi2sd`; includes one `{rd-sae}` form and plain forms.

Dependencies: depends on an external assembler option not encoded in the file itself. The file only makes sense in a harness that passes `-mevexwig=1`.

Integration role: option-sensitive parser/encoding regression test, likely guarding behavior changes introduced by the `-mevexwig` mode.

Risks: because the controlling flag is outside the source, this file alone is ambiguous. Coverage is intentionally narrow and may only catch a specific historical bug.

Study notes: the contrast between SAE and non-SAE forms suggests the option affects EVEX eligibility/selection for conversion instructions rather than just mnemonic acceptance.
