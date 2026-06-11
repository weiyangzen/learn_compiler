# Research: sources/bpf-next/arch/sparc/kernel/unaligned_32.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/unaligned_32.c`
- Purpose: SPARC32 unaligned access trap handling, with a fast in-kernel emulation path for ordinary integer loads/stores and signal delivery for user faults.
- Important symbols/config: instruction decoders (`decode_direction`, `decode_access_size`, `decode_signedness`), register-window helpers, `compute_effective_address()`, `kernel_unaligned_trap()`, `user_unaligned_trap()`.
- Dependencies/integration: depends on `una_asm_32.S`, exception-table fixups, perf software fault accounting, and window/register access conventions.
- Risks/study notes: kernel support intentionally excludes FP and atomic-style cases (`dir == both`); those escalate hard. `maybe_flush_windows()` is a strong clue that register-window state is part of the unaligned ABI, not just an implementation detail.
