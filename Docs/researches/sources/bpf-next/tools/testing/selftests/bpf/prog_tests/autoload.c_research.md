# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoload.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoload.c`
- Purpose: validates autoload gating at load time, especially that a broken program can be excluded so the rest of the object still loads and attaches.
- Important symbols: `test_autoload()`, `bpf_program__set_autoload(skel->progs.prog3, false)`, and `CHECK(...)` assertions on `prog*_called`.
- Dependencies/config: uses `test_autoload.skel.h`; assumes `prog3` is intentionally unloadable and that successful attach is observable through BSS flags.
- Integration role: exercises the common libbpf workflow of `open()` -> selectively disable autoload -> `load()` -> `attach()`.
- Risks/study notes: the final assertions intentionally expect `prog1`/`prog2` not to fire and `prog3`’s call flag state to remain set from its own logic or preexisting value semantics; this test is only understandable together with the BPF object layout.
