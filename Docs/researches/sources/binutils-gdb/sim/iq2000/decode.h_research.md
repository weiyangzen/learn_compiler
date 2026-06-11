# Research: sources/binutils-gdb/sim/iq2000/decode.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/decode.h`
- Purpose: public declarations for the generated decoder and IQ2000BF instruction/semantic-format enums.
- Key symbols/config: `iq2000bf_decode`, `iq2000bf_init_idesc_table`, semantic init hooks, exhaustive `IQ2000BF_INSN_TYPE` enum, `IQ2000BF_SFMT_TYPE` enum, and model/profiling callback declarations.
- Dependencies/integration: shared by engine, semantics, model, and simulator setup code to agree on instruction numbering and format IDs.
- Risks/study notes: instruction enum order is ABI-like within generated simulator components because tables index by these values.
