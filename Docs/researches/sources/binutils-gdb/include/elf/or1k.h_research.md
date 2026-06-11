# Research: sources/binutils-gdb/include/elf/or1k.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/or1k.h`
- Purpose: OR1K relocation definitions including classic absolute/PC-relative, GOT/PLT, dynamic relocations, multiple TLS models, and newer page/low13 forms.
- Important config: `EF_OR1K_NODELAY` is the only visible `e_flags` bit here, so most ABI richness sits in relocation selection rather than header flags.
- Risks/study notes: The file mixes several split-immediate schemes (`HI16`, `AHI16`, `SLO16`, `PG21`, `LO13`) that likely map to distinct instruction encodings; codegen must select the exact family, not treat them as formatting variants.
