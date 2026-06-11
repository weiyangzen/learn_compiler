# Research: sources/bpf-next/tools/scripts/syscall.tbl

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/scripts/syscall.tbl`
- Purpose: canonical syscall number table for newer architectures.
- Important symbols/configuration: per-line schema is syscall number, ABI/tag, name, implementation symbol, optional compat symbol; includes arch-specific reserved ranges and newer syscall assignments through `rseq_slice_yield`.
- Dependencies: consumed by kernel tooling/code generation, not by C code directly in this prompt.
- Integration role: ABI source of truth for syscall numbering across arches and compat variants.
- Risks: editing is ABI-sensitive; reordering or renumbering breaks user/kernel contract. Duplicate-number lines are intentional across ABI classes and must be preserved carefully.
- Study notes: useful for tracing introduction points of newer syscalls (`bpf`, `io_uring_*`, `clone3`, `openat2`, `mseal`, etc.).
