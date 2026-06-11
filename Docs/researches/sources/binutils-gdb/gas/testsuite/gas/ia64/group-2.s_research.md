# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/group-2.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/group-2.s`
Similar to `group-1.s`, but uses `.gnu.linkonce.t.foo,"axG",@progbits,foo,comdat` and a more normal `foo` procedure with `.prologue`. It complements the previous test by exercising older linkonce naming plus explicit COMDAT metadata. Study note: together, the two files show both generic and legacy grouped text-section forms.
