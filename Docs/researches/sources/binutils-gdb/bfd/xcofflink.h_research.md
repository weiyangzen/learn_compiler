# Research: sources/binutils-gdb/bfd/xcofflink.h

Source group: `group-000152-fabc99be6b8c`
Grouped report: `Docs/researches/groups/group-000152-fabc99be6b8c_research.md`

## `sources/binutils-gdb/bfd/xcofflink.h`

Purpose: small public interface between `ld` and the XCOFF BFD backend. It exposes the control surface that the linker emulation layer uses to initialize XCOFF linking, size/build dynamic sections, manage imports/exports, and drive stub handling.

Important symbols and configuration:
- `struct bfd_xcoff_link_params` is the only visible config object here.
- Its fields define the stub integration contract:
  - `stub_bfd`: BFD that owns linker-generated stub sections.
  - `add_stub_section`: callback to create a stub section near a source section.
  - `layout_sections_again`: callback used when new stubs force another layout pass.
- Exported functions cover:
  - import/export and archive import-path handling: `bfd_xcoff_split_import_path`, `bfd_xcoff_set_archive_import_path`, `bfd_xcoff_import_symbol`, `bfd_xcoff_export_symbol`
  - linker bookkeeping: `bfd_xcoff_link_record_set`, `bfd_xcoff_link_count_reloc`, `bfd_xcoff_record_link_assignment`, `bfd_xcoff_link_init`
  - dynamic-section lifecycle: `bfd_xcoff_size_dynamic_sections`, `bfd_xcoff_build_dynamic_sections`, `bfd_xcoff_link_generate_rtinit`
  - stub lifecycle: `bfd_xcoff_size_stubs`, `bfd_xcoff_build_stubs`

Dependencies:
- Depends on BFD core types (`bfd`, `asection`, `bfd_link_info`, `bfd_link_hash_entry`, `bfd_size_type`, `bfd_vma`).
- Acts as the boundary between generic linker orchestration and the implementation in `xcofflink.c`.

Integration role:
- `ld` populates `bfd_xcoff_link_params`, calls `bfd_xcoff_link_init`, then uses the declared APIs at defined linker phases.
- Stub creation is explicitly cooperative: BFD decides when stubs are needed, but `ld` supplies placement and relayout callbacks.

Risks and study notes:
- The header is intentionally minimal; most behavior is encoded in call ordering and callback semantics rather than types.
- The three callback fields are high leverage: wrong `stub_bfd` ownership or relayout behavior would break stub addressability and final relocation layout.
- When studying integration, map each declaration here to its implementation in `xcofflink.c`; this header is the phase boundary, not the behavior definition.
