# Research: sources/elfutils/tests/vendorelf.c

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/elfutils/tests/vendorelf.c`
- Purpose: libelf/gelf write-readback test for vendor-specific ELF files with nonstandard `e_type` and an added program header.
- Important symbols: `check_elf(fname, class, use_mmap)` creates a fresh ELF, initializes `GElf_Ehdr`, adds one `GElf_Phdr`, writes to disk, reopens, and verifies field preservation.
- Dependencies: `libelf`, `gelf`, standard file APIs; uses both normal and mmap-backed modes (`ELF_C_WRITE[_MMAP]`, `ELF_C_READ[_MMAP]`).
- Integration role: confirms libelf can construct and persist minimal ELF32/ELF64 binaries even when `e_type = ET_LOOS + 1`.
- Risks: hardcodes `EM_X86_64` even for ELF32, which is acceptable for this focused serialization test but not a generic template; exits immediately on any mismatch.
- Study notes: this is a good small example of the `gelf_newehdr`/`gelf_newphdr`/`gelf_update_*` flow and of verifying on-disk round trips.
