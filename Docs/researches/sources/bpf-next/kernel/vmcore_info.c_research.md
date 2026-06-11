# Research: sources/bpf-next/kernel/vmcore_info.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/vmcore_info.c`
- Purpose: builds the `VMCOREINFO` note and backing buffers used by crash dumps/kdump tools, and logs recoverable hardware-error metadata.
- Important symbols: global `vmcoreinfo_data`, `vmcoreinfo_note`, `vmcoreinfo_append_str()`, `crash_save_vmcoreinfo()`, `append_elf_note()`, `hwerr_log_error_type()`, init function `crash_save_vmcoreinfo_init()`.
- Dependencies/config: depends on arch hooks (`arch_crash_save_vmcoreinfo`, `paddr_vmcoreinfo_note`), kexec/crash infrastructure, kallsyms, and many `VMCOREINFO_*` macros to emit layout/symbol metadata.
- Integration role: serializes kernel build/runtime layout details into a note that postmortem tools parse to understand the crashed kernel’s data structures and symbols.
- Risks: fixed-size `VMCOREINFO_BYTES` buffer truncates with warning; safe-copy logic can redirect the active buffer at crash time; emitted metadata must stay synchronized with consumer expectations in crash analysis tools.
- Study notes: the init function is mostly a catalog of exported structure offsets/symbols. The actual note format logic is small: append text records into `vmcoreinfo_data`, then package them as an ELF note in `update_vmcoreinfo_note()`.
