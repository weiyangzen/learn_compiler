# Research: sources/bpf-next/drivers/staging/octeon/ethernet-util.h

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-util.h`
- Purpose: tiny utility header for translating hardware buffer pointers and mapping IPD ports to interface/index numbers.
- Key symbols: `cvm_oct_get_buffer_ptr()`, `INTERFACE()`, `INDEX()`.
- Dependencies/integration: used throughout RX/TX/common code to bridge Octeon hardware addressing conventions into driver logic.
- Risks: `INTERFACE()` panics on illegal port mappings, so callers assume hardware topology is valid.
- Study notes: virtual POW device is special-cased as interface `10`.
