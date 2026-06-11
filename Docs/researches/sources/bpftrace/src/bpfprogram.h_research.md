# Research: sources/bpftrace/src/bpfprogram.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfprogram.h`
- Purpose: public interface for the single-program libbpf wrapper.
- Important symbols: `class BpfProgram`, `set_*` mutators, `fd()`, `bpf_prog()`.
- Dependencies: libbpf, feature/BTF/config/probe metadata.
- Integration role: minimal object used by bytecode loading and probe attachment layers.
