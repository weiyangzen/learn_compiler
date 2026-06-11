# Research: sources/bpf-next/arch/microblaze/kernel/hw_exception_handler.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/hw_exception_handler.S`
Real-mode hardware exception dispatcher plus fast handlers for unaligned access and MMU storage/TLB faults. Important symbols are `_MB_HW_ExceptionVectorTable`, `_hw_exception_handler`, `handle_*_exception`, `finish_tlb_load`, `tlb_skip`, and the `lw_table`/`sw_table` register-specific fixup trampolines; it depends on page-table bit definitions, `CURRENT_TASK`, and `asm-offsets`. Risks are dense: manual page-table walking, mixed MMU/noMMU assumptions, fixup tables, and register-precise unaligned emulation.
