# Research: sources/binutils-gdb/gdb/features/s390-acr.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-acr.xml`
Reusable S/390 access-register fragment. It declares `acr0`-`acr15` as 32-bit `uint32` in group `access`, and is included by many 31-bit and 64-bit S/390 target manifests. Its integration role is shared composition; no standalone architecture or OSABI is set here. Study note: fragment-level reuse is heavy in the S/390 family, so auditing one include affects many generated targets.
