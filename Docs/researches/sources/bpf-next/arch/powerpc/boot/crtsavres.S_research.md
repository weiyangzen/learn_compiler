# Research: sources/bpf-next/arch/powerpc/boot/crtsavres.S

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/crtsavres.S`
32-bit-only compiler support stubs for saving/restoring GPRs, derived from GCC runtime assembly. It provides `_savegpr_*`, `_restgpr_*`, and `_restgpr_*_x` entry points used by compiler-generated prologues/epilogues under certain PPC32 ABIs.

Dependencies are PPC32 calling convention expectations; PPC64 explicitly errors out because the linker supplies equivalent helpers there. Integration role: boot-wrapper runtime support to satisfy compiler-generated calls without dragging in external libgcc pieces. Study note: the code is linear fallthrough sequences, so symbol placement is semantically important.
