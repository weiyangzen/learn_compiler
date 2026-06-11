# Research: sources/elfutils/libdwfl/linux-kernel-modules.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/linux-kernel-modules.c`
- Purpose: implement standard helpers for locating/reporting the running kernel and kernel modules, plus offline `/lib/modules/...` reporting.
- Important symbols/config: `dwfl_linux_kernel_find_elf`, `dwfl_linux_kernel_report_kernel`, `dwfl_linux_kernel_report_modules`, `dwfl_linux_kernel_report_offline`, `dwfl_linux_kernel_module_section_address`, constants like `KNOTESFILE`, `MODULELIST`, `KSYMSFILE`.
- Dependencies: filesystem walking via `fts`, `/proc` and `/sys` Linux interfaces, debuginfo search callback, build-id reporting, module reporting APIs.
- Integration role: Linux-specific module discovery layer for both live-kernel and on-disk analysis workflows.
- Risks/study notes: many heuristics reflect kernel conventions rather than guaranteed ABI, e.g. inferring module names from `.ko` filenames, section-name truncation workarounds, and guessing kernel bounds from `/proc/kallsyms`.
