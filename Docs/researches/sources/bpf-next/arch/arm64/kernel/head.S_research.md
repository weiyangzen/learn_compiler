# Research: sources/bpf-next/arch/arm64/kernel/head.S

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/head.S`
Purpose: earliest arm64 boot path from image entry through EL setup, MMU enable, initial page tables, and primary/secondary CPU handoff into C. Key symbols are `primary_entry`, `record_mmu_state`, `init_kernel_el`, `__enable_mmu`, `__primary_switch`, `secondary_holding_pen`, and `__secondary_switched`; macros like `init_cpu_task` and `update_early_cpu_boot_status` encode critical ABI with C structs. Dependencies include linker-provided image symbols, idmap and swapper page tables, EL2/VHE helpers, cache maintenance routines, and early stack/per-CPU conventions. Integration role: this is the root of all kernel execution state and also the failure-reporting path for unsupported granules or VA modes. Risks are strict ordering/barrier requirements, endianness/MMU state transitions, and reliance on position-specific execution in `.idmap.text`. Study notes: read it as two flows: primary boot to `start_kernel()`, and secondary boot to `secondary_start_kernel()`.
