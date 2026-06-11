# Research: sources/bpf-next/kernel/params.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/params.c`
- Purpose: parses kernel/module parameters, provides standard type handlers, manages dynamic string storage, and exports sysfs attributes for parameters.
- Important symbols: `parse_args()`, `parse_one()`, `param_set_*` / `param_get_*` helpers, `param_array_ops`, `param_ops_charp/bool/...`, `kernel_param_lock/unlock()`, `module_param_sysfs_setup()`.
- Configuration: `CONFIG_SYSFS` enables locking and sysfs exposure; `CONFIG_MODULES` switches between built-in/global mutex usage and per-module mutexes.
- Dependencies: kernel parameter tables, security lockdown (`KERNEL_PARAM_FL_HWPARAM`), tainting for unsafe params, kobject/sysfs module infrastructure, dynamic allocation tracking via `kmalloced_params`.
- Integration role: common substrate for boot command line parsing and runtime `/sys/module/.../parameters/*` access, including built-in pseudo-modules under `/sys/module`.
- Risks and study notes: `param_array()` mutates the input buffer in place; `charp` parameters use tracked allocations so replacement strings can be freed later. Unsafe parameters can taint the kernel or be blocked by lockdown.
