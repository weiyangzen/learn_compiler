# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd.s`
Purpose: positive AMD64 `movslq/movsxd` coverage. Important items: valid sign-extend from 32-bit source to 64-bit or narrower destination forms accepted by GAS, with Intel syntax aliases. Integration role: encoding/alias acceptance for AMD64 flavor. Risks/study notes: watch the distinction between `movslq` and generic `movsxd` spelling.
