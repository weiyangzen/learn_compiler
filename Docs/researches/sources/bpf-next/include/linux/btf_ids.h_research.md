# Research: sources/bpf-next/include/linux/btf_ids.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/btf_ids.h`
Purpose: defines runtime containers for BTF ID sets and a macro DSL that emits `.BTF_ids` linker-section records for later patch-up by the `resolve_btfids` tool. Key pieces are `struct btf_id_set`, `struct btf_id_set8`, the `BTF_ID*`, `BTF_SET*`, and `BTF_KFUNCS_*` macros, plus fallback dummy definitions when `CONFIG_DEBUG_INFO_BTF` is off. Dependencies include compiler/stringify helpers and linker/assembler support; integration role is build-time generation of sorted ID lists consumed by BPF/BTF subsystems. Risk/study note: comments explicitly warn that layout changes must stay in lockstep with `resolve_btfids`, so these macros are ABI-like build tooling interfaces.
