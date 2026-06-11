# Research: sources/bpf-next/arch/x86/kernel/callthunks.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/callthunks.c`
- Purpose: call-depth thunk patching for x86 text, replacing direct calls with padded thunk entrypoints that account for call depth and support debug/accounting.
- Important symbols/configuration: `__call_sites[]`, `skl_call_thunk_template`, `patch_dest()`, `patch_call()`, `callthunks_patch_builtin_calls()`, `callthunks_translate_call_dest()`, optional `x86_call_depth_emit_accounting()` for BPF JIT, `debug-callthunks` boot param.
- Dependencies: instruction decoder (`insn_decode_kernel()`), text patching (`text_poke_*`), kallsyms/module core-text helpers, alternative/static call infrastructure, module loader, BPF JIT, debugfs, and CPU feature `X86_FEATURE_CALL_DEPTH`.
- Integration role: post-processes builtin and module call sites, translates future call destinations for patched text, and exposes per-CPU debug counters when enabled.
- Risks: assumes valid NOP padding before target symbols; wrong decode or padding causes warnings or skipped patching; concurrent text modification is serialized by `text_mutex`; skip list is manual and correctness-sensitive.
- Study notes: the core mechanism is “decode direct call -> verify destination in core text -> synthesize thunk into alignment padding before destination -> rewrite call target to thunk”.
