# Research: sources/binutils-gdb/gdb/alpha-obsd-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-obsd-tdep.c`
- Purpose: OpenBSD/Alpha ABI support, mainly for randomized signal trampoline recognition and sigcontext recovery.
- Important symbols: `alphaobsd_sigtramp_offset` treats any page-aligned trampoline mapping as dynamic and returns intra-page offset; `alphaobsd_pc_in_sigtramp` validates the mapped page by checking two specific instructions (`lda $0,103($31)` and `call_pal callsys`); `alphaobsd_sigcontext_addr` derives `struct sigcontext *` differently depending on current PC phase within the trampoline.
- Dependencies: Alpha common tdep, OpenBSD shared-library resolver skip hook `obsd_skip_solib_resolver`, NetBSD regset iterator reused via `alphanbsd_iterate_over_regset_sections`.
- Integration role: installs OpenBSD ABI defaults, software single-step, SVR4 solib ops, and signal-frame hooks through `alpha_gdbarch_tdep`.
- Risks: detection assumes 8192-byte pages and fixed instruction offsets in the trampoline page; cross-version or ABI drift would affect unwinding. Reusing NetBSD regset section iterator implies core layout compatibility assumptions.
- Study notes: the sigcontext logic shows three distinct handoff phases: argument register, stack spill, then reload for `sigreturn`.
