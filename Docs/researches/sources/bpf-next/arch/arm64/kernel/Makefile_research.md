# Research: sources/bpf-next/arch/arm64/kernel/Makefile

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/Makefile`
Purpose: build manifest and per-object compiler/instrumentation policy for `arch/arm64/kernel`.

Important symbols/configuration: object lists by `CONFIG_*`, special flags removing ftrace or stack protector on sensitive files, KASAN/KCOV disablement on hot/fragile units, and explicit dependencies for embedded `vdso*.so` into wrapper objects.

Dependencies/integration: feeds Kbuild for core arm64 kernel objects, compat support, KVM-adjacent pieces, vDSO wrapping, and subdirs like `probes/` and `pi/`.

Risks/study notes: many flags are correctness-driven, not just optimization. Example: `syscall.o` disables stack protector due to randomized kernel stack offset, and `entry-common.o` disables KCOV because noinstr is insufficient alone.
