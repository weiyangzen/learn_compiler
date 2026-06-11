# Research: sources/bpf-next/arch/s390/kernel/os_info.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/os_info.c`
Purpose: maintains a page-aligned OS-info structure shared through absolute lowcore, plus crash-kernel support for importing selected OS-info entries from old memory.

Important symbols/configuration: page-aligned static `os_info`; checksum helper `os_info_csum()`; entry setters `os_info_entry_add_data()`/`_val()` and `os_info_crashkernel_add()`; `os_info_init()` publishes the physical pointer to lowcore; under `CONFIG_CRASH_DUMP`, `os_info_old_init()` validates and copies old entries such as `OS_INFO_VMCOREINFO` and `OS_INFO_REIPL_BLOCK`.

Dependencies: lowcore absolute access, checksum helper `cksm`, oldmem copying, KASLR symbols, image boundary symbols, IPL dump-type detection.

Integration role: common metadata handoff used by reboot/crash/kdump code; `ipl.c` writes reIPL block/flags through this interface, and crash code reads prior-kernel data back.

Risks: old-entry import trusts entry lengths enough to allocate and copy buffers from old memory; initialization is lazy and one-shot under crash mode; checksum mismatch silently drops old entries after logging.

Study notes: the structure is ABI-like shared firmware/crash metadata. Follow writers in this file and consumers in `ipl.c`/`machine_kexec.c`.
