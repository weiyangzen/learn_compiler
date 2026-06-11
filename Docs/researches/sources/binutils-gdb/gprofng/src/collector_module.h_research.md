# Research: sources/binutils-gdb/gprofng/src/collector_module.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/collector_module.h`
This header defines the module/plugin ABI between `libcollector.so` and loadable collector modules. The two core structs are `CollectorUtilFuncs`, a libc/syscall indirection table used to avoid direct symbol binding, and `CollectorInterface`, which exposes registration, experiment I/O, frame/UID generation, heap allocators, TLS keys, and debug logging; modules implement `ModuleInterface`. Dependencies are low-level libc/POSIX headers plus `gp-defs.h`, and the file exposes ABI-relevant enums/macros such as `sp_origin_t`, `FRINFO_*`, `CM_Array`, and `COLLECTOR_MODULE_ERR`. The main study point is ABI sensitivity: field order is explicitly constrained, many function-pointer signatures are varargs-based, and any layout/signature change would break separately built modules.
