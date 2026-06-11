# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle.s`
Extensive TPREL relocation-range matrix. It defines many `.tbss` symbols at carefully chosen offsets and emits `movz/movk` sequences for `tprel_g1/g0_nc` and `tprel_g2/g1_nc/g0_nc` variants across boundary values. Integration role is exhaustive TLS Local Exec relocation encoding/range coverage. Study note: this is one of the densest relocation study files in the subset.
