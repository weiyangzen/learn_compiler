# Research: sources/bpf-next/security/ipe/hooks.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/hooks.h`
- Purpose: public hook prototypes and IPE hook enum definitions.
- Important symbols: `enum ipe_hook_type`, hook prototypes, and optional blob-integrity setters behind config guards.
- Dependencies/config: includes fs, binfmt, security, block, and fs-verity headers because prototypes are kernel-hook-shaped.
- Integration role: shared declarations used by `ipe.c` to register hooks and by other IPE translation units.
- Risks/study notes: `IPE_HOOK_INVALID` is just `__IPE_HOOK_MAX`; code generally assumes only real hook values are passed to audit/eval.
