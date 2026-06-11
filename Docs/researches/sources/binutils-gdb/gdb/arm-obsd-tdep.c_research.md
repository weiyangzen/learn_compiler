# Research: sources/binutils-gdb/gdb/arm-obsd-tdep.c

Source group: `group-000282-a4e713f0b7c3`
Grouped report: `Docs/researches/groups/group-000282-a4e713f0b7c3_research.md`

## `sources/binutils-gdb/gdb/arm-obsd-tdep.c`
Purpose: OpenBSD/ARM ABI support, mainly signal-trampoline unwinding, breakpoint customization, shared-library behavior, and core-regset hookup.

Important symbols/configuration:
- `armobsd_sigframe_init(...)` reconstructs register save locations from an OpenBSD signal frame, assuming `struct sigcontext` begins at `sp + 16`.
- `armobsd_sigframe` defines the trampoline instruction pattern and its unwinder callback.
- OpenBSD-specific Thumb breakpoint encodings are in `arm_obsd_thumb_{le,be}_breakpoint`.
- `armobsd_init_abi(...)` sets FP defaults, installs the trampoline unwinder, shared-library hooks, longjmp layout, regset iterator, structure-return convention, single-step handler, and endianness-specific Thumb breakpoints.

Dependencies:
- Frame-unwinding infrastructure: `trad-frame.h`, `tramp-frame.h`.
- OpenBSD shared code from `obsd-tdep.h`.
- ARM target support and SVR4 solib handling from `arm-tdep.h` and `solib-svr4.h`.

Integration role:
- This is the OpenBSD ARM `gdbarch` initializer; it teaches GDB how to unwind kernel-delivered signal trampolines and how to interact with OpenBSD userland ABI conventions.

Risks:
- Signal-frame offsets are hard-coded (`sp + 16`, PC at `+76`, GPRs starting `+12`); kernel ABI drift would break unwinding.
- It depends on external `armbsd_iterate_over_regset_sections`, which is not visible here; behavior of core-note handling cannot be assessed from this subset.
- The breakpoint override only touches Thumb; ARM breakpoint bytes come from broader ARM defaults.

Study notes:
- OpenBSD/ARM defaults to `pcc_struct_return`, unlike many modern ABIs.
- The trampoline pattern matches explicit `swi SYS_sigreturn` / `swi SYS_exit` sequences, so unwinding is signature-based rather than symbol-based.
