# Research: sources/bpf-next/sound/pci/ctxfi/cthardware.c

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/cthardware.c`
Purpose: tiny hardware-object factory/utilities layer. Key symbols: `create_hw_obj()` dispatches to `create_20k1_hw_obj()` or `create_20k2_hw_obj()` and stamps `pci/chip_type/model`; `destroy_hw_obj()` chooses the backend destructor from the PCI device ID; `get_field()` and `set_field()` implement generic masked bitfield extraction/insertion. Integration role: hides chip-family selection from higher layers and provides reusable bitfield helpers heavily used by backend control-block code. Risks/study notes: `destroy_hw_obj()` keys off raw device IDs `0x0005/0x000B`, so adding variants means updating this switch; `get_field/set_field` assume contiguous masks and warn on zero masks only.
