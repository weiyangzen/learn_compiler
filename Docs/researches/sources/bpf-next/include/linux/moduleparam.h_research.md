# Research: sources/bpf-next/include/linux/moduleparam.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/moduleparam.h`
- Defines the kernel/module parameter system: metadata emission, parameter registration, sysfs exposure, type checking, parser ops, and standard parameter types.
- Important symbols: `MODULE_INFO`, `module_param*` macro family, `struct kernel_param`, `struct kernel_param_ops`, `parse_args()`, `param_ops_*`, `module_param_array*`, `module_param_string`, `module_param_hw*`.
- Integration role: built-in kernel command-line parameters and loadable module parameters both compile down through this interface into `__param` and `.modinfo` sections.
- Risks/study notes: this file mixes compile-time metaprogramming with runtime parsing. Permission verification, unsafe/hardware parameter flags, and locking around mutable parameter storage (`kernel_param_lock()`) are the main correctness points.
