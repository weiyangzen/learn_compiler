# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-invalid.s`
Extensive negative matrix for SME2/SVE2p1 multi-vector `ld1b` addressing. It rejects bad tuple lengths and alignments, wrong predicate kinds (`p8` vs `pn8/z`), bad base/index register classes, illegal immediate/mul-vl ranges, bad indexed addressing shifts/extensions, and malformed non-contiguous register lists. Integration role is major address-parser robustness coverage; study note: this file effectively enumerates the legal tuple/register-address constraints for the byte load/store family.
