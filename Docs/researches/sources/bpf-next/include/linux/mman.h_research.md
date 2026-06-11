# Research: sources/bpf-next/include/linux/mman.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mman.h`
- Purpose: internal mmap/mprotect flag/protection translation and VM commit accounting helpers.
- Important symbols/config:
  - Normalizes optional arch/uapi flags such as `MAP_32BIT`, `MAP_SYNC`, `MAP_HUGE_*` to zero when absent.
  - `LEGACY_MAP_MASK` defines historically accepted mmap flags when a filesystem/device does not provide `->mmap_validate()`.
  - Commit accounting globals: `sysctl_overcommit_memory`, `vm_committed_as`, optional `vm_committed_as_batch`, plus `vm_acct_memory()` / `vm_unacct_memory()`.
  - `calc_vm_prot_bits()` maps `PROT_*` to internal `VM_*`; `calc_vm_flag_bits()` maps `MAP_*` to `VM_*`, with arch hooks.
  - Validation hooks: `arch_validate_prot()`, `arch_validate_flags()`, `arch_memory_deny_write_exec_supported()`.
- Dependencies/integration:
  - Sits between UAPI `linux/mman.h`, core MM (`linux/mm.h`), and arch-specific `asm/mman.h` overrides.
  - Used by mmap/mprotect syscall paths and drivers/filesystems validating user mappings.
- Risks:
  - Silent arch overrides can change semantics substantially; default helpers are permissive.
  - `LEGACY_MAP_MASK` preserves compatibility by ignoring some flags entirely (`MAP_EXECUTABLE`, `MAP_DENYWRITE`), which is easy to miss when auditing behavior.
- Study notes:
  - `_calc_vm_trans` is the core bit-translation trick; understanding it explains how user-visible flags become `vm_flags`.
