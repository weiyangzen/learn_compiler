# Research: sources/binutils-gdb/bfd/vms.h

Source group: `group-000151-d8e97d1026cd`
Grouped report: `Docs/researches/groups/group-000151-d8e97d1026cd_research.md`

## `sources/binutils-gdb/bfd/vms.h`
- Purpose: central public header for BFD VMS support, defining shared constants, record buffer structs, debug macros, and function prototypes consumed by VMS-specific backends.
- Important symbols/configuration: `VMS_BLOCK_SIZE`, `MAX_OUTREC_SIZE`, and `MIN_OUTREC_LUFT` are the core layout/buffer constants. `enum file_format_enum` distinguishes foreign vs native VMS record storage. `struct vms_rec_rd` and `struct vms_rec_wr` define the shared record I/O state shapes.
- API surface: exports string-save helpers, record-output helpers, filename/time conversion helpers, and `bfd_vms_set_section_flags`. `VMS_DEBUG` controls whether `vms_debug2` expands to tracing calls or nothing.
- Dependencies: includes `<time.h>` and relies on BFD types (`bfd`, `bfd_vma`, `asection`, `asymbol`, `flagword`, `bool`) already being visible to includers.
- Integration role: this header is the narrow waist between generic BFD code and VMS backend implementation files such as `vms-misc.c` and `vms-lib.c`.
- Risks: debug macro setup is asymmetric: when `VMS_DEBUG` is false only `vms_debug2` is defined, so code must avoid direct `vms_debug` use outside guarded blocks. The header exposes ownership-sensitive helpers (`vms_get_module_name`, `_bfd_vms_save_*`) without documenting allocator expectations beyond comments in source.
- Study notes: use this as the map of shared VMS concepts before diving into backend files; it tells you which helpers are intended for reuse and which constants shape on-disk record/block behavior.
