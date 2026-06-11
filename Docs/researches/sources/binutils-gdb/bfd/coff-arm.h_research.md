# Research: sources/binutils-gdb/bfd/coff-arm.h

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-arm.h`
- Purpose: small public interface for ARM COFF interworking support used outside this C file, especially from linker-side code.
- Important symbols: declares `bfd_arm_allocate_interworking_sections`, `bfd_arm_process_before_allocation`, and `bfd_arm_get_bfd_for_interworking`.
- Dependencies: relies on BFD core types `bfd` and `struct bfd_link_info`; implementation lives in `coff-arm.c`.
- Integration role: this header is the handshake point between the ARM COFF backend and the linker/emulation code that decides when to create and size glue sections.
- Risks: no additional abstractions or comments about ordering constraints beyond one-line descriptions; callers must know the required sequencing from implementation/comments elsewhere.
- Study notes: read this header together with the interworking block in `coff-arm.c`; the API surface is intentionally narrow.
