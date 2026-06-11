# Research: sources/bpf-next/tools/bpf/bpftool/main.h

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/main.h`
- Purpose: shared bpftool umbrella header defining CLI macros, globals, helper prototypes, command registration types, and optional-feature shims.
- Important symbols: argument macros (`NEXT_ARG`, `GET_ARG`, `REQ_ARGS`, `BAD_ARG`), global externs, `struct cmd`, `struct obj_refs`, attach/help string constants, pointer conversion helpers, and optional crypto/disassembly wrappers.
- Dependencies: libbpf headers, `skel_internal.h`, kernel BPF headers, `json_writer.h`, and `hashmap`.
- Integration role: binds the whole bpftool codebase together; most translation units include this for globals and helper declarations.
- Risks: heavy inclusion surface increases compile-time coupling; `#pragma GCC poison u8...` deliberately forbids kernel-only integer aliases and can surprise new code; many helpers are weak-linked or feature-gated, so behavior depends on build configuration.
- Study notes: read this first when navigating the subset because it explains shared globals, bootstrap-vs-full command availability, and the helper APIs each command expects.
