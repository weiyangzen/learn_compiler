# Research: sources/bpf-next/arch/parisc/kernel/traps.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/traps.c`
- Purpose/integration: Central trap/interruption dispatcher, register dumping, fatal-oops path, break/kprobe/kgdb handling, HPMC/LPMC handling, and page-fault routing.
- Key symbols/deps/risks/study notes: `show_regs()`, `die_if_kernel()`, `handle_break()`, `handle_interruption()`, `parisc_terminate()`, `early_trap_init()` depend on unwind, PDC, page-fault code, perf software events, kfence, kgdb, and kprobes. This is one of the highest-risk files: it mixes user-signal delivery, kernel fatal paths, firmware crash-state import, and special-case emulation/fixups; visible oddity is `is_valid_bugaddr()` always returning `1`, which weakens validation.
