# Research: sources/bpf-next/arch/arm/include/asm/uaccess.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/uaccess.h`
Purpose: C-side ARM user-memory access layer, including scalar get/put, bulk copy/clear, PAN enable/restore, and fault-tolerant kernel memory helpers. Key symbols/config: `uaccess_save_and_enable()`/`uaccess_restore()`, `uaccess_mask_range_ptr()`, inline `get_user`/`put_user` machinery, asm exception-table load/store helpers, `raw_copy_to/from_user`, `clear_user`, `strncpy_from_user`, `strnlen_user`. Dependencies/integration: couples MMU config, PAN/domain settings, extable fixups, Spectre mitigations, and architecture copy routines. Risks/study notes: this is security-critical code; note the difference between checked and nocheck variants, the explicit zeroing-on-fault behavior, and the architecture-dependent halfword/dword assembly paths.
