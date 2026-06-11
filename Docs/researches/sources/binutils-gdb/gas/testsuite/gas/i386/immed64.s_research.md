# Research: sources/binutils-gdb/gas/testsuite/gas/i386/immed64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/immed64.s`
Purpose: 64-bit counterpart of `immed32.s`, expanded with `movabsq` and push-immediate forms. Important symbols/config: `.equiv early/late`, unresolved `xtrn`, `pushq/pushw/push`; integration role: validates immediate relocation selection and sign/zero-extension-sensitive encodings in 64-bit mode; risks/study notes: push-immediate and `movabs` forms are the special cases worth comparing against generic arithmetic immediates.
