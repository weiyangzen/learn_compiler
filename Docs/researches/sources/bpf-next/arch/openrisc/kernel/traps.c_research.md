# Research: sources/bpf-next/arch/openrisc/kernel/traps.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/traps.c`
- Purpose: trap handlers, register/stack dumps, and illegal-instruction emulation for `lwa/swa`.
- Important symbols: `die`, `show_registers`, `do_*` exception handlers, `simulate_lwa`, `simulate_swa`, globals `lwa_flag/lwa_addr`.
- Dependencies/integration: invoked from `entry.S`; uses unwinder, exception tables, signal delivery, FPU state, and uaccess helpers.
- Risks/study notes: `lwa/swa` emulation uses global state, so it is inherently CPU/thread-sensitive unless exceptions cannot interleave dangerously; `in_delay_slot()` may read instruction memory directly; debug output walks stack/code with fault-prone `__get_user`.
