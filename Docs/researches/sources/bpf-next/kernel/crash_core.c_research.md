# Research: sources/bpf-next/kernel/crash_core.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/crash_core.c`
Purpose: core crash dump/kexec support: vmcoreinfo copying, crash-time kexec jump, ELF core header construction, reserved-memory resizing, per-CPU crash notes, and hotplug-aware crash-image updates.

Important symbols/configuration:
- `crash_notes` stores per-CPU ELF notes; initialized by `crash_notes_memory_init()`.
- `__crash_kexec()` performs the actual crash-kernel handoff after saving vmcoreinfo and shutting down the machine.
- `crash_prepare_elf64_headers()` builds PT_NOTE/PT_LOAD headers from CPUs and `struct crash_mem`.
- `CONFIG_CRASH_DUMP` gates dump-path logic; `CONFIG_CRASH_HOTPLUG` adds live crash-image updates for CPU/memory hotplug.

Dependencies/integration:
- Tied to `kexec`, crash resources, ELF note helpers, vmcoreinfo, CPU hotplug (`cpuhp_setup_state_nocalls()`), memory notifiers, and arch-specific protect/unprotect/update hooks.
- Hotplug path assumes the loaded crash image contains mutable segments such as `elfcorehdr`.

Risks:
- Crash path uses low-level locking and panic arbitration; mis-ordering here is fatal.
- `crash_exclude_mem_range()` mutates sorted ranges in place and may split ranges; callers must provision `max_nr_ranges`.
- Hotplug update support depends on architecture guarantees about writable/excluded segments.

Study notes:
- `crash_exclude_mem_range()` and `crash_handle_hotplug_event()` are the best concentrated logic to study.
- `kexec_should_crash()` explains when panic/oops paths invoke crash kexec immediately.
