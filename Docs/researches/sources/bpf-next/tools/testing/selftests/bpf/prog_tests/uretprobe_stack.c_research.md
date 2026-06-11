# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uretprobe_stack.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uretprobe_stack.c`
- Purpose: verifies user stack traces captured from entry and return uprobes across a controlled nested call chain and a USDT point.
- Important symbols: `target_{1..4}()`, linker section boundary symbols `__start_/__stop_...`, `struct range`, `validate_stack()`, and `test_uretprobe_stack()`.
- Dependencies: `uretprobe_stack.skel.h`, `../sdt.h`, linker-generated section symbols.
- Integration role: compares recorded IP stacks in BPF `.bss` against known address ranges of test functions and the caller section.
- Risks: depends on function placement staying within dedicated sections and on stack unwinding fidelity.
- Study notes: stack expectations are checked in reverse order because the deepest frame is the most recent stack entry.
