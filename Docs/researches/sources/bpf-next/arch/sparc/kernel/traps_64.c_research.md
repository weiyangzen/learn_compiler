# Research: sources/bpf-next/arch/sparc/kernel/traps_64.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/traps_64.c`
- Purpose: central sparc64 trap/exception implementation for TL0/TL1 faults, software traps, FPU traps, unaligned/memory faults, machine-check/ECC paths, and trap-block initialization.
- Important symbols/config: `struct tl1_traplog`, `bad_trap*()`, `{spitfire,sun4v}_{insn,data}_access_exception*()`, `is_no_fault_exception()`, `die_if_kernel()`, `trap_block[]`, `trap_init()`. Feature-gated branches include `CONFIG_PCI`, `CONFIG_DEBUG_BUGVERBOSE`, and platform selection via `tlb_type`.
- Dependencies/integration: tightly coupled to trap-table assembly labels (`tl0_*`, `tl1_*`), exception tables for kernel uaccess fixups, FPU emulation helpers (`handle_popc`, `handle_ldf_stq`, `vis_emul`, `do_mathemu`), hypervisor/sun4v error queues, and low-level cache/MMU ASIs.
- Risks/study notes: this file mixes synchronous fault delivery, fatal machine-check recovery, and runtime trap-vector patching; correctness depends on exact trap type numbers, `pt_regs` layout, `thread_info` offsets, and cache/error-register sequencing. The Cheetah/Jalapeno error paths are especially stateful and worth reading alongside the trap vectors they patch.
