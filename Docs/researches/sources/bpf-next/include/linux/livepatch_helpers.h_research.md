# Research: sources/bpf-next/include/linux/livepatch_helpers.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/livepatch_helpers.h`
- Purpose: helper macros for livepatch modules, covering callback registration, static-call fallback, and syscall patch wrapper generation.
- Important symbols: `KLP_*_CALLBACK()` section-placement macros, `KLP_STATIC_CALL(name)`, and `KLP_SYSCALL_DEFINE{1..6}` / `__KLP_SYSCALL_DEFINEx` for x86_64.
- Dependencies/integration: relies on livepatch core headers, syscall wrapper macros, section annotations, and module/vmlinux naming via `KLP_OBJNAME`.
- Risks/study notes: callback pointers are emitted into a discard section for tooling discovery; `KLP_STATIC_CALL` intentionally de-optimizes to an indirect call for module-owned static call keys; syscall helper support is explicitly architecture-conditional here.
