# Research: sources/bpftool/src/main.h

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/main.h`
- Purpose: central shared header for bpftool command modules, exporting globals, argument-parsing macros, helper declarations, shared enums, and feature-conditional stubs.
- Important symbols/config: `NEXT_ARG`, `REQ_ARGS`, `GET_ARG`, and related macros are the dominant CLI parsing idiom; `enum bpf_obj_type` is bpftool-local and used for pinned/ref tables; weak declarations allow bootstrap builds where only a subset of commands is present.
- Dependencies/integration: pulls in libbpf, kernel BPF headers, `bpf/skel_internal.h`, `json_writer.h`, and exposes almost all cross-module helper contracts seen in this subset.
- Risks/study notes: the argument macros are concise but side-effect-heavy and can obscure control flow; `#pragma GCC poison u8/u16/...` is a deliberate safeguard against kernel-only typedef leakage into userspace code; the header mixes frontend concerns, low-level BTF/disasm interfaces, and signing hooks, so it is the main coupling point in this directory.
