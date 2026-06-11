# Research: sources/bpf-next/tools/testing/selftests/x86/entry_from_vm86.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/entry_from_vm86.c`
- Purpose: exercises kernel entry/exit behavior from vm86 mode for faults, traps, sysenter/syscall/int80, STI/POPF corner cases, UMIP emulation, and signal framing.
- Important symbols/config: 16-bit `vmcode` blob with labels for each scenario; `do_test()` decodes `vm86()` return reasons; `do_umip_tests()` inspects memory-side effects of emulated privileged instructions.
- Dependencies: 32-bit build, `vm86()` support in kernel and hardware/config, executable low memory mapping at `0x10000`, `helpers.h`.
- Integration role: covers legacy x86 entry paths that need special-case handling and are easy to regress.
- Risks: heavily architecture- and config-dependent; some cases intentionally accept multiple outcomes (`rettype == -1`); direct signal/ucontext inspection assumes Linux vm86 conventions.
- Study notes: SIGILL/SIGSEGV handlers verify that signal frames reflect normal user mode, not vm86 mode.
