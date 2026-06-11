# Research: sources/bpf-next/arch/arm/kernel/phys2virt.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/phys2virt.S`
- Purpose: boot/module-time patcher for position-variable phys<->virt conversion sequences and global offset variables.
- Important symbols/config: `__fixup_pv_table`, `__fixup_a_pv_table`, exported data `__pv_phys_pfn_offset`, `__pv_offset`, Thumb2 and ARM patch loops, `CONFIG_ARM_LPAE`.
- Dependencies: head.S boot state (`r8 = phys_offset`), patch tables bracketed by `__pv_table_begin`/`__pv_table_end`, endian helpers.
- Integration role: computes `PHYS_OFFSET - PAGE_OFFSET`, stores it globally, and rewrites instruction immediates in pre-emitted stub sequences so later phys/virt helpers are constant-folded in-place.
- Risks: hard requirement that offset is 2 MiB aligned; separate Thumb/ARM/LPAE encoding logic is intricate; failure loops forever in early boot.
- Study notes: this is self-patching code that edits instruction streams rather than maintaining a runtime arithmetic helper.
