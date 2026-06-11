# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/load_unaligned_zeropad.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/load_unaligned_zeropad.c`
Purpose: userspace harness that validates `load_unaligned_zeropad()` by faulting over a protected page and emulating kernel exception-table fixup behavior in a SIGSEGV handler. Important symbols/config: `segv_handler()`, `setup_segv_handler()`, `do_one_test()`, two-page `mmap`, `mprotect`, and `__start___ex_table/__stop___ex_table`. Integration role: functional verification of the imported asm primitive and exception-table metadata. Risks/study notes: test correctness depends on section layout and on `UCONTEXT_NIA()`/`utils.h` abstractions not shown here.
