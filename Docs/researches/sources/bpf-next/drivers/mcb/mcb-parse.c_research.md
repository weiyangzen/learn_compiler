# Research: sources/bpf-next/drivers/mcb/mcb-parse.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/mcb-parse.c`
- Shared Chameleon table parser. It reads the FPGA header, optional BAR descriptor block, then iterates descriptor cells and instantiates `mcb_device` objects for general device descriptors.
- Key symbols: `chameleon_parse_cells()` is the entry point; `chameleon_get_bar()` chooses explicit BARs vs implicit `mapbase`; `chameleon_parse_gdd()` converts raw descriptor fields into `mcb_device` IDs/resources and calls `mcb_device_register()`.
- Risks/study notes: `chameleon_parse_bdd()` is a stub returning 0, so bridge descriptors are effectively ignored; the parser trusts the caller’s mapping while walking variable-length tables, which is why the caller-side “header first, maybe remap later” pattern is important to scrutinize; BAR descriptors reject counts outside `1..CHAMELEON_BAR_MAX`.
