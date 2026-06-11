# Research: sources/bpf-next/arch/parisc/include/asm/text-patching.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/text-patching.h`
Purpose: declarations for live kernel text patching.

Important symbols/configuration:
- `patch_text()` / `patch_text_multiple()` stop-machine patch APIs.
- `__patch_text()` / `__patch_text_multiple()` assume machine already stopped.

Dependencies/integration:
- Used by alternatives, kgdb, jump labels, tracing, or other runtime patchers.

Risks/study notes:
- Distinction between stopped and non-stopped variants is safety-critical.
- Header provides no barriers or cache/TLB semantics; callers depend on implementation correctness.
