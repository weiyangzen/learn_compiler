# Research: sources/binutils-gdb/gdb/features/s390x-te-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-te-linux64.c`
Generated 64-bit S/390x Linux target with TDB trace support but no vector or guarded-storage features. It appends the TDB bank after core/access/FPR and Linux system regs. Integration role is the trace-enabled midpoint in the S/390x feature ladder. Risk is selection accuracy: TE, TEVX, VX, and GS variants are architecturally close but register-layout incompatible past the shared prefix.
