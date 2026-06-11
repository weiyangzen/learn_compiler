# Research: sources/bpf-next/arch/x86/kernel/perf_regs.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/perf_regs.c`
- Purpose: maps x86 `pt_regs`/XMM state into perf’s register-sampling ABI and validates requested register masks.
- Important symbols/config: `pt_regs_offset[]`, `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`. Behavior diverges heavily between `CONFIG_X86_32` and `CONFIG_X86_64`.
- Dependencies/integration: ties perf sample register indices to `struct pt_regs` layout, `struct x86_perf_regs` container layout, `user_64bit_mode()`, and NMI context detection.
- Risks: register index ABI must remain stable. The 64-bit NMI path is defensive because `task_pt_regs()` may be mid-setup; it can return `ABI_NONE` rather than sampling corrupted user state.
- Study notes: the per-CPU `nmi_user_regs` copy on x86_64 is the key special-case to understand for perf-in-NMI correctness.
