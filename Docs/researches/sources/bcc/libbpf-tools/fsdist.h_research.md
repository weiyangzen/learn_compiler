# Research: sources/bcc/libbpf-tools/fsdist.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsdist.h`
- Purpose/role: shared filesystem-op enum and histogram layout for `fsdist`.
- Key points: `enum fs_file_op` defines the BPF/userspace index order, and `struct hist` is a `MAX_SLOTS` array. Study note: userspace labels histograms using its own `file_op_names[]`, so enum ordering is the ABI.
