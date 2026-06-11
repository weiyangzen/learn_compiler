# Research: sources/bpf-next/arch/openrisc/kernel/unwinder.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/unwinder.c`
- Purpose: actual stack unwinder, frame-pointer-aware when enabled, raw scan otherwise.
- Important symbols: `struct or1k_frameinfo`, `or1k_frameinfo_valid`, `unwind_stack`.
- Dependencies/integration: relies on stack layout conventions (`fp`, return address, top marker) and `__kernel_text_address`.
- Risks/study notes: frame-pointer mode marks entries reliable only if chained tops match exactly; non-frame-pointer mode reports only unreliable text-address scans.
