# Research: sources/bpf-next/lib/crypto/mpi/Makefile

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mpi/Makefile`
- Purpose: build manifest for the kernel MPI multiprecision library.
- Important symbols/config: `obj-$(CONFIG_MPILIB) = mpi.o`; `mpi-y` enumerates generic limb helpers and higher-level MPI operations.
- Dependencies/integration: Kbuild aggregates the listed objects into `mpi.o` when `CONFIG_MPILIB` is enabled.
- Risks/study notes: object ordering can matter for duplicate symbol resolution only if multiple implementations exist elsewhere; here it mainly documents library composition.
