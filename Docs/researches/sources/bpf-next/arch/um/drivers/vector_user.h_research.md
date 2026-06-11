# Research: sources/bpf-next/arch/um/drivers/vector_user.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vector_user.h`
- Purpose: public interface for UML vector-network user backends.
- Important symbols: transport string constants (`TRANS_*`), GRE/L2TP constants, `struct arglist`, `struct vector_fds`, and prototypes for open/I/O/BPF/vnet-header helpers.
- Dependencies/integration: shared by vector driver code that needs parsed interface specs and the split RX/TX FD model.
- Risks/study notes: header-level `*_LEN` macros depend on `strlen()` at use sites rather than fixed constants; `struct arglist` is fixed-size and relies on callers not exceeding `MAXVARGS`.
