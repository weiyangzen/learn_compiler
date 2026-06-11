# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe.c`
- Purpose: tests classic uprobe/uretprobe attachment, symbol-version disambiguation in shared libraries, and x86_64 register/IP rewriting by uprobes.
- Important symbols: `urand_spawn()`, `test_uprobe_attach()`, `regs_common()`, `regs_ip()`, and assembly helpers `uprobe_regs_change_trigger()` / `uprobe_regs_change()`.
- Dependencies: `test_uprobe.skel.h`, local `urandom_read` and `liburandom_read.so`, x86_64 `pt_regs`.
- Integration role: covers both normal attach behavior and architecture-specific register manipulation semantics exposed to BPF.
- Risks: shared-library symbol resolution is intentionally subtle because of versioned `urandlib_api` exports; x86-specific paths are architecture-gated.
- Study notes: the manual attach case demonstrates why exact symbol version strings matter when multiple dynamic symbols share a base name.
