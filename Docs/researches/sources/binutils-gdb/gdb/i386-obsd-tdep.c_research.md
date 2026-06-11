# Research: sources/binutils-gdb/gdb/i386-obsd-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-obsd-tdep.c`
- Purpose: OpenBSD/i386 ABI support for signal trampolines, uthread register save areas, kernel trapframe unwinding, and basic regset layout.
- Important symbols: `i386obsd_sigtramp_p`; global `i386obsd_sigtramp_start_addr`/`end_addr`; `i386obsd_sc_reg_offset`; uthread helpers `i386obsd_supply_uthread` / `i386obsd_collect_uthread`; trapframe machinery `i386obsd_tf_reg_offset`, `i386obsd_trapframe_cache`, `i386obsd_trapframe_sniffer`; `i386obsd_init_abi`.
- Dependencies: OpenBSD/base BSD ABI helpers, frame unwind infrastructure, `bsd-uthread`, SVR4 solib support, generic i386/i387 code.
- Integration role: registers OpenBSD OSABI, installs signal-trampoline detection, user-thread register access callbacks, and a custom unwinder for kernel `calltrap`/`syscall1`/interrupt frames.
- Risks: sigtramp detection is heuristic and version-dependent, based on page alignment plus signature search; uthread offsets and trapframe offsets are hard-coded from libc/kernel layouts.
- Study notes: this file covers both userland and kernel debugging paths. The trapframe unwinder terminates when `%cs` shows a user-space transition, which is a key boundary rule.
