# Research: sources/binutils-gdb/gdb/features/s390x-tevx-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-tevx-linux64.c`
Generated 64-bit S/390x Linux target with both TDB and vector extensions. It combines true 64-bit core state, Linux pseudo-registers, TDB trace regs, and the S/390 vector model. Integration role is a high-capability runtime target description for GDB. Risk lies in the long chained numbering and the hybrid vector register scheme, which makes off-by-one or wrong-feature selection especially costly.
