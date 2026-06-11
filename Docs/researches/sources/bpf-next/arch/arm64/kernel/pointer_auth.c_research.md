# Research: sources/bpf-next/arch/arm64/kernel/pointer_auth.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/pointer_auth.c`
Purpose: arm64 pointer-authentication task controls exposed through prctl/regset paths. Key symbols: `ptrauth_prctl_reset_keys()`, `ptrauth_set_enabled_keys()`, `ptrauth_get_enabled_keys()`, and `arg_to_enxx_mask()`. Dependencies: CPU feature checks, random key generation, task thread state, and SCTLR user-bit definitions. Integration: manages per-task PAC keys and enable masks, synchronizing `thread.sctlr_user` with live hardware for `current`. Risks/study notes: rejects compat tasks and unsupported key classes; updates to SCTLR are wrapped in preemption disable because context-switch code consumes `thread.sctlr_user` as an optimization.
