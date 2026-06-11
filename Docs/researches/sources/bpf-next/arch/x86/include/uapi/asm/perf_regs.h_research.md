# Research: sources/bpf-next/arch/x86/include/uapi/asm/perf_regs.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/perf_regs.h`
Purpose: register enumeration for x86 perf sample register capture. Important symbols: `enum perf_event_x86_regs`, `PERF_REG_X86_{32,64,XMM}_MAX`, `PERF_REG_EXTENDED_MASK`. Dependencies/integration: perf ABI between kernel sampling and userspace decoders. Risks/study notes: XMM regs consume two bit positions because they are 128-bit, which matters when building masks.
