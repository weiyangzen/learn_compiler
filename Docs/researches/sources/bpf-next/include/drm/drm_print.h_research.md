# Research: sources/bpf-next/include/drm/drm_print.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_print.h`
Purpose: unified DRM printing/logging abstraction plus compatibility macros. Important symbols: debug categories `DRM_UT_*`, `drm_printer`, printer constructors (`drm_seq_file_printer`, `drm_info_printer`, `drm_dbg_printer`, `drm_err_printer`, `drm_line_printer`, `drm_coredump_printer`), `drm_printf`/`drm_puts`, and the large set of `drm_*`/deprecated `DRM_*` logging macros. Dependencies: printk/device logging, dynamic debug, DRM device, seq_file, devcoredump support. Integration role: standardizes how core and drivers emit logs/debugfs/coredump text while honoring `drm.debug`; risks are category misuse, relying on deprecated macros, and the visible `drm_debug_enabled_instrumented()` debug stub affecting hot paths if left as-is. Study notes: distinguish printer APIs from direct log macros; they solve different problems.
