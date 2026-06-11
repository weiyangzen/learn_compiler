# Research: sources/bpf-next/fs/proc/vmcore.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/proc/vmcore.c`
- Purpose: implements `/proc/vmcore`, exposing the previous kernel’s crash dump as an ELF core file backed by old memory, synthesized ELF headers/notes, and optional device dump/device-RAM extensions.
- Important symbols: global layout state in `vmcore_list`, `elfcorebuf`, `elfnotes_buf`, `vmcore_size`; proc hooks `open_vmcore`, `read_vmcore`, `mmap_vmcore`; callback registry `register_vmcore_cb()` / `unregister_vmcore_cb()` guarded by `vmcore_mutex` and `vmcore_cb_srcu`; ELF-note merge pipeline `merge_note_headers_elf{32,64}()` and PT_LOAD rewriting `process_ptload_program_headers_elf{32,64}()`.
- Dependencies/config: heavily tied to ELF core structures, oldmem accessors (`copy_oldmem_page*`, `elfcorehdr_read*`), procfs, mm/mmap helpers, and optional `CONFIG_PROC_VMCORE_DEVICE_DUMP`, `CONFIG_PROC_VMCORE_DEVICE_RAM`, `CONFIG_MMU`, `CONFIG_S390`.
- Integration role: converts architecture-supplied crash headers into a stable user-visible vmcore layout, updates program-header offsets to match the synthetic file image, zero-fills sparse/non-RAM PFNs, and lets drivers contribute extra dump notes or PT_LOAD device RAM segments.
- Risks: offset math is subtle across header, note, device-dump, and PT_LOAD regions; callback registration after open is explicitly treated as abnormal; mmap path must preserve sparse-hole semantics via zero-page remaps; note parsing trusts `n_namesz/n_descsz` enough to walk remote data and only bounds-check against `p_memsz`.
- Study notes: trace the data flow as `parse_crash_elf_headers()` -> note merge -> PT_LOAD list build -> `__read_vmcore()` / `mmap_vmcore()`; the ABI-relevant part is that exported ELF program headers are rewritten so user space sees one merged `PT_NOTE` plus contiguous `PT_LOAD` file offsets.
