# Research: sources/bpf-next/arch/arm/lib/copy_template.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/copy_template.S`
Shared forward-copy engine used by `memcpy`, `copy_to_user`, and `copy_from_user`. It is parameterized by load/store byte/word/burst macros, stack save/restore macros, and word-size shift constants; the template handles aligned fast paths, misaligned source reconstruction, tail copies, optional cache-line alignment macros, and defines `copy_abort_preamble/end` for callers’ fault paths. This is a core reuse point: correctness depends on each includer supplying macros with matching fault semantics and unwind annotations.
