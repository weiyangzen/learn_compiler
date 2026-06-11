# Research: sources/bpf-next/arch/powerpc/kexec/crash.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/crash.c`
- Purpose: PPC64 crash-kexec/kdump orchestration. It stops CPUs, captures CPU state, runs crash shutdown handlers safely, and maintains crash-image metadata for hotplug updates.
- Important symbols/config:
  - Timeouts: `PRIMARY_TIMEOUT`, `SECONDARY_TIMEOUT`, `IPI_TIMEOUT`, `REAL_MODE_TIMEOUT`.
  - SMP crash entry uses `cpus_in_crash`, `crash_ipi_callback()`, `crash_kexec_prepare_cpus()`, `crash_kexec_secondary()`.
  - Fault containment uses `setjmp`/`longjmp` with `crash_shutdown_buf`, `handle_fault()`, `crash_shutdown_cpu`.
  - Crash shutdown handler registry: `crash_shutdown_register()` / `_unregister()`, capped by `CRASH_HANDLER_MAX`.
  - `default_machine_crash_shutdown()` distinguishes system reset entry, saves CPU state, masks interrupts, safely executes registered handlers, then calls platform `kexec_cpu_down`.
  - `sync_backup_region_phdr()` synchronizes `image->arch.backup_start` with the ELF program header whose `p_paddr == BACKUP_SRC_START`.
  - Hotplug support (`CONFIG_CRASH_HOTPLUG`) updates elfcorehdr or crash FDT in place via `update_crash_elfcorehdr()` / `update_crash_fdt()`.
- Dependencies/integration:
  - Relies on generic crash infrastructure (`crashing_cpu`, `crash_save_cpu`, `machine_kexec_mask_interrupts`, `crash_prepare_elf64_headers`) and PowerPC debug/interrupt hooks.
  - `update_crash_fdt()` calls `update_cpus_node()` from `core_64.c`.
- Risks:
  - Handler registry is tiny; registration failure is runtime-only.
  - Many flows rely on polling/timeouts rather than hard guarantees.
  - Hotplug update temporarily nulls `kexec_crash_image`; concurrent users must tolerate that.
- Study notes:
  - Separate the “panic-time CPU stop” path from the “preloaded image metadata maintenance” path.
  - The `setjmp` protection around shutdown handlers is a key reliability mechanism.
