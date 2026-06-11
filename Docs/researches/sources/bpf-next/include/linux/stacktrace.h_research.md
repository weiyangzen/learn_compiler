# Research: sources/bpf-next/include/linux/stacktrace.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stacktrace.h`
- Purpose / key symbols / deps: generic stack-walking and stacktrace capture API. Supports arch-provided callback walkers under `CONFIG_ARCH_STACKWALK`, generic save/print helpers under `CONFIG_STACKTRACE`, a legacy `struct stack_trace` interface when arch stackwalk is absent, and reliable-trace API gated by `CONFIG_HAVE_RELIABLE_STACKTRACE`.
- Integration / risks / study notes: this header cleanly separates architecture walking from generic formatting/storage. Risks are explicit: reliability guarantees only exist through dedicated interfaces, non-current task walking requires inactive/pinned stacks, and the fallback reliable helper returns `-ENOSYS` when unsupported.
