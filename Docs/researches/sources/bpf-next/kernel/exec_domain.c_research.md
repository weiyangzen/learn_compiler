# Research: sources/bpf-next/kernel/exec_domain.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/exec_domain.c`
Purpose: minimal execution-domain/personality support in this tree slice.

Important symbols/configuration:
- `execdomains_proc_show()` exposes a fixed `/proc/execdomains` entry that reports only the native Linux domain.
- `SYSCALL_DEFINE1(personality, ...)` returns the old `current->personality` and, unless passed `0xffffffff`, applies `set_personality()`.

Dependencies/integration:
- Depends on procfs only when `CONFIG_PROC_FS` is enabled.
- Hooks via `module_init(proc_execdomains_init)` and the `personality` syscall entrypoint.

Risks:
- This implementation is intentionally thin; all real personality semantics live elsewhere (`set_personality()` and ABI-specific consumers).
- `/proc/execdomains` is informational and hardcoded here, so it does not enumerate dynamic or historical domain structures.

Study notes:
- The file shows that modern personality handling is no longer centered on a rich exec-domain registry here; this code mostly preserves the syscall/API surface.
