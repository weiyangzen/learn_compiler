# Research: sources/binutils-gdb/include/elf/aarch64.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/elf/aarch64.h`
- Purpose: AArch64 ELF ABI header for BFD, defining program/section/dynamic tags, attribute-tag enums, symbol flags, and a large relocation-number table for both ILP32 (`P32`) and LP64.
- Important symbols/configuration: program headers `PT_AARCH64_*`; section names/types `SEC_AARCH64_ATTRIBUTES`, `SHT_AARCH64_*`; section flags `SHF_ENTRYSECT`, `SHF_COMDEF`; dynamic tags `DT_AARCH64_*`; symbol other-bit `STO_AARCH64_VARIANT_PCS`; attribute enums `Tag_Feature_Set`, `Tag_PAuth_Info`; relocation enum generated via `START_RELOC_NUMBERS` with families for ABS/PREL, MOVW group relocs, GOT/TLS/TLSDESC, control flow, and dynamic relocations.
- Dependencies: includes `elf/reloc-macros.h` and expects generic ELF constants like `PT_LOPROC`, `SHT_LOPROC`, `DT_LOPROC`.
- Integration role: canonical constants for AArch64 assemblers, linkers, loaders, disassemblers, and ELF inspection tools; relocation numbering is the central cross-component ABI.
- Risks: relocation space is dense and split across P32 and LP64 variants with similar names; aliasing relocs are conditionally suppressed under `RELOC_MACROS_GEN_FUNC`; ABI evolution is reflected in newer MTE/pauth section types and dynamic tags, so old consumers may lag.
- Study notes: study relocations by family rather than numerically: absolute/PC-relative, page+lo12 address synthesis, GOT, TLS models, TLSDESC, then runtime dynamic relocs. That matches how code generators and linkers use them.
