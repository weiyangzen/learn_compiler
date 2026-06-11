# Research: sources/bpf-next/drivers/comedi/drivers/das08.h

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das08.h`
- Purpose and integration: common contract for all DAS08 front-ends; defines board capability metadata, private driver state, and the exported `das08_common_attach()` entry point.
- Important symbols/configuration: `enum das08_ai_encoding` and `enum das08_lrange` drive data decoding and range-table selection; `struct das08_board_struct` captures per-board channel counts, offsets, encoding, and I/O size; `struct das08_private_struct` stores shared control-register bits and optional programmable-gain lookup.
- Risks and study notes: front-end drivers must set `dev->board_ptr` and allocate `dev->private` before calling the common attach path; the abstraction is intentionally narrow and hardware-specific.
