# Research: sources/bpf-next/arch/sparc/kernel/urtt_fill.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/urtt_fill.S`
- Purpose: common fixup path when user return-from-trap fill handling needs to re-enter the kernel and dispatch a fault/misalignment/data-access path.
- Important symbols/config: `user_rtt_fill_fixup_common`, per-CPU/context reload, `FAULT_CODE_WINFIXUP`, sun4v patch sites, and conditional dispatch on `%g3`.
- Dependencies/integration: calls `do_sparc64_fault()`, `sun4v_do_mna()`, `mem_address_unaligned()`, `sun4v_data_access_exception()`, `spitfire_data_access_exception()`, and assumes exact `thread_info`/`pt_regs` offsets.
- Risks/study notes: this code rewrites `%tl`, `%pstate`, global level, and saved fault metadata by hand. It is worth studying with the trap entry/return code, because its safety assumptions are mostly implicit.
