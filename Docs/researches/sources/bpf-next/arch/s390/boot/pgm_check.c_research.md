# Research: sources/bpf-next/arch/s390/boot/pgm_check.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/pgm_check.c`
- Purpose: early program-check handler that either applies exception-table fixups or emits a crash dump and halts in disabled-wait.
- Important symbols: `print_stacktrace()` walks `struct stack_frame` on boot stack; `ex_handler()` scans `__start___ex_table..__stop___ex_table` and only handles `EX_TYPE_FIXUP`; `do_pgm_check()` prints version, command line, fault code, KASLR offsets, PSW, GPRs, last break address, then converts current PSW to disabled wait.
- Dependencies/integration: uses boot console helpers from `printk.c`, lowcore/PSW accessors, symbol formatting `%pS`, KASLR globals, and exception table metadata emitted by linker/build.
- Risks/study notes: exception-table scan is linear; stacktrace assumes valid aligned backchain progression; after dumping, handler does not recover except via explicit extable fixup.
