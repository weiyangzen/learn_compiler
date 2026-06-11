# Research: sources/binutils-gdb/gdb/features/s390-fpr.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-fpr.xml`
Shared S/390 floating-point register fragment. It defines `fpc` and `f0`-`f15` as 64-bit doubles, grouped under `float`. This fragment is reused across both 31-bit and 64-bit S/390 descriptions, stabilizing FPR numbering and type semantics. Risk is mostly transitive: an edit here changes every composed S/390 target.
