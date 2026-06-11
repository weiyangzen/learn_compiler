# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/neponset.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/neponset.h`
Minimal public interface for the Neponset daughterboard: NCR bit definitions and `neponset_ncr_frob()` helpers. Integration role is board-control access for other Assabet code; risk is that the helpers assume the runtime global driver state in `neponset.c` is already initialized.
