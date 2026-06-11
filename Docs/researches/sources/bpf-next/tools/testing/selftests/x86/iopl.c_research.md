# Research: sources/bpf-next/tools/testing/selftests/x86/iopl.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/iopl.c`
- Purpose: tests `iopl(2)` semantics, especially that elevated IOPL does not wrongly enable `CLI/STI`, that `outb` permissions behave correctly across restore/fork, and that privilege transitions are enforced.
- Important symbols/config: `try_cli()`, `try_sti()`, and `try_outb()` classify outcomes as faulted, emulated, or unexpectedly effective.
- Dependencies: x86 privileged-instruction behavior, `sys/io.h`, root privileges to raise IOPL, CPU affinity.
- Integration role: targets kernel emulation/virtualization corner cases, including historical Xen-related behavior.
- Risks: comments already note platform differences (`iopl` unsupported, emulated CLI/STI); some success paths are defined as either fault or NOP, reflecting non-uniform kernel behavior.
- Study notes: the test intentionally combines IOPL and `ioperm` to verify restore paths do not corrupt the I/O bitmap.
