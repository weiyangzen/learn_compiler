# Research: sources/bpf-next/arch/arm/boot/compressed/hyp-stub.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/hyp-stub.S`
- Purpose: reuses the shared ARM hypervisor-mode stub implementation inside the decompressor build.
- Important symbols/config: `#include "../../kernel/hyp-stub.S"`.
- Dependencies/integration: enabled when `CONFIG_ARM_VIRT_EXT=y`; used by `head.S` for HYP-mode boot/return paths.
- Risks/study notes: wrapper only, but it feeds a sensitive privilege-mode transition path.
