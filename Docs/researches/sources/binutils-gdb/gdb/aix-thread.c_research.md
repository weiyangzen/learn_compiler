# Research: sources/binutils-gdb/gdb/aix-thread.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/aix-thread.c`
Purpose: AIX pthread debugging target layer built on `libpthdebug`, plus register/memory bridging between GDB and AIX kernel/user threads.

Important symbols/configuration:
- `aix_thread_target` overrides thread-target operations: wait/resume, register fetch/store, thread list sync, memory xfer, Ada PTID mapping.
- Per-inferior state: `aix_thread_variables` tracks `pd_able`, `pd_active`, `pd_session`, stub breakpoint address, arch width, and exited threads.
- Callback table `pd_callbacks` supplies symbol lookup, memory/register access, and allocation hooks to `libpthdebug`.

Dependencies/integration:
- Integrates deeply with AIX APIs: `ptrace`, `getthrds`, `sys/pthdebug.h`, PowerPC register layouts, VMX/VSX contexts.
- Uses GDB observer hooks (`new_objfile`, `inferior_created`) to detect threaded programs and activate the target.
- Implements `get_ada_task_ptid`, which directly affects `ada-tasks.c` on AIX.

Risks:
- Complex split between kernel threads and user threads; some operations go through `ptrace`, others through `pthdb`.
- Many ptrace paths explicitly tolerate `EPERM` or partial failure and zero registers, which preserves UI behavior but can mask accuracy issues.
- Thread synchronization logic is nontrivial and tailored to `libpthdebug` quirks documented in comments.
- Architecture-specific assumptions are pervasive: PowerPC register numbering, 32/64-bit modes, VMX/VSX availability.

Study notes:
- The lifecycle is: detect pthreaded inferior -> set stub breakpoint -> initialize `pthdb` session -> sync thread lists on stops.
- Register handling dominates the file; separate mentally into user-thread context ops and kernel-thread ptrace ops.
