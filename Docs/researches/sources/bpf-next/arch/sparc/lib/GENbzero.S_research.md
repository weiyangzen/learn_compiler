# Research: sources/bpf-next/arch/sparc/lib/GENbzero.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/lib/GENbzero.S`
- Purpose: generic sparc64 `memset`/`bzero`/`clear_user` implementations plus a runtime patcher that rewrites legacy entry points to branch here.
- Important symbols/config: `GENmemset`, `GENbzero`, `GENclear_user`, `generic_patch_bzero`, `EX_ST` extable wrapper, and `GEN_DO_PATCH` branch-patching macro.
- Dependencies/integration: uses `%asi`-based stores, `__ex_table` fixups to `__retl_o1_asi`, and rewrites symbols such as `memset`, `__bzero`, and `__clear_user`.
- Risks/study notes: this is both a library routine and self-patching code. The distinction between normal kernel stores (`ASI_P`) and `clear_user` with `ASI_AIUS` is the key integration detail.
