# Research: sources/binutils-gdb/gdb/ia64-vms-tdep.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/ia64-vms-tdep.c`
- Purpose: OpenVMS-specific IA-64 ABI override layer, mainly replacing default unwind-table discovery and long-double format selection.
- Important symbols/configuration: `ia64_vms_find_proc_info_x`, `ia64_vms_put_unwind_info`, `ia64_vms_get_dyn_info_list`, and `ia64_openvms_init_abi`.
- Dependencies: reuses generic IA-64 target data from `ia64-tdep.h`, GDB OSABI registration, and libunwind descriptor/accessor structures when enabled.
- Integration role: overrides the generic libunwind descriptor installed by `ia64-tdep.c` so that unwind data is fetched from `TARGET_OBJECT_OPENVMS_UIB` instead of ELF `PT_IA_64_UNWIND` tables.
- The OpenVMS path parses a target-provided 32-byte UIB record, validates unwind-info version `1`, allocates unwind blobs with `xmalloc`, and sets `lsda`/`handler` fields for libunwind consumption.
- Risks/study notes: unwind-data ownership is manual and version-sensitive, and OSSD is explicitly unhandled; if OpenVMS emits unwind extensions beyond GCC’s common case, unwinding may be incomplete.
