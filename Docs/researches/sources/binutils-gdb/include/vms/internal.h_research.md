# Research: sources/binutils-gdb/include/vms/internal.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/internal.h`
- Purpose: host-endian/internal representations for selected VMS image-section descriptors.
- Important symbols: `struct vms_internal_eisd`, `vms_internal_gbl_eisd`, and linked-list wrapper `vms_internal_eisd_map`.
- Dependencies: uses BFD types `bfd_vma` and `file_ptr` without including their definitions, so this header assumes inclusion from BFD-aware translation units.
- Integration role: bridges raw `eisd.h` records into parsed forms used by BFD logic, including output-file position tracking through `file_pos`.
- Risks/study notes: only EISD has an internal mirror here; other VMS records remain external-layout-only, so format conversion logic is probably uneven across record families.
