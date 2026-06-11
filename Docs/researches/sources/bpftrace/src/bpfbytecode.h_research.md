# Research: sources/bpftrace/src/bpfbytecode.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfbytecode.h`
- Purpose: public interface for the BPF ELF/object wrapper and related load errors.
- Important symbols: `BpfLoadError`, `HelperVerifierError`, `class BpfBytecode`.
- Dependencies: libbpf, `BpfMap`, `BpfProgram`, feature/config/resource types, global vars.
- Integration role: state object carrying loaded or loadable BPF programs/maps across runtime phases.
- Risks: move-only semantics are intentional because `bpf_object` ownership is unique and destructor timing matters.
