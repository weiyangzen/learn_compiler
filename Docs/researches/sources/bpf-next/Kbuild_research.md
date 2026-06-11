# Research: sources/bpf-next/Kbuild

Source group: `group-000674-84d5309eada2`
Grouped report: `Docs/researches/groups/group-000674-84d5309eada2_research.md`

## `sources/bpf-next/Kbuild`
Purpose: top-level kernel build orchestration for generated headers, sanity checks, and directory descent.

- Important symbols/configuration:
  Generated artifacts include `include/generated/bounds.h`, `timeconst.h`, `asm-offsets.h`, and `rq-offsets.h`; phony target `prepare`; syscall check target `missing-syscalls`; header integrity check target set `atomic-checks`.
- Dependencies:
  Uses kernel build macros like `filechk`, `if_changed`, `if_changed_dep`; depends on generated assembly files from `kernel/`, `arch/$(SRCARCH)/`, and `scripts/checksyscalls.sh`; requires `bc`, shell, compiler, and optionally `sha1sum`.
- Integration role:
  This is the pre-recursion build spine. It ensures architecture/time/scheduler offsets and syscall/header sanity are established before descending into major subsystems via `obj-y` and config-gated `obj-$(CONFIG_...)`.
- Risks:
  Tool availability matters: missing `sha1sum` downgrades an atomic-header integrity check to a warning; generated-header ordering is strict, so dependency mistakes would poison later compilation.
- Study notes:
  The file shows the kernel’s two-layer build pattern: first generate global derived headers/checks, then recurse into subsystem directories selected by architecture and config.
