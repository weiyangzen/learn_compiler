# Research: sources/bpf-next/tools/testing/selftests/x86/sigreturn.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/sigreturn.c`
Purpose: comprehensive x86 sigreturn/IRET/SYSRET regression test focusing on CS/SS restoration, espfix behavior, LDT/GDT segment handling, and several historical CVE-class failure modes. Important symbols: LDT selector setup (`setup_ldt()`, `add_ldt()`), selector inspectors `cs_bitness()` and `is_valid_ss()`, signal handlers `sigusr1`, `sigtrap`, `sigusr2`, and test drivers `test_valid_sigreturn()`, `test_bad_iret()`, `test_nonstrict_ss()`. Dependencies/integration: pulls descriptor definitions from kernel headers, uses `modify_ldt`, `set_thread_area`, hand-written `int3` trampoline, alternate signal stack, and `helpers.h`; tightly coupled to x86 signal-frame ABI (`ucontext_t`, `UC_SIGCONTEXT_SS`, `UC_STRICT_RESTORE_SS`). Risks/study notes: this file is highly architecture- and kernel-version-sensitive; many checks intentionally target corner cases where old kernels crashed or leaked state, so study the comments around espfix, 16-bit SS behavior, and strict-vs-nonstrict SS restore before changing anything.
