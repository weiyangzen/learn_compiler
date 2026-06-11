# Research: sources/elfutils/backends/bpf_reloc.def

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/bpf_reloc.def`
Purpose: tiny relocation table for BPF (`NONE`, `64_64`, `64_32`) with usage masks. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: source of relocation naming and validation for BPF objects.

Risks/study notes: coverage is intentionally minimal; any new BPF relocation support starts here.
