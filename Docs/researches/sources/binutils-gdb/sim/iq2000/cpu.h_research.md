# Research: sources/binutils-gdb/sim/iq2000/cpu.h

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/cpu.h`
- Purpose: generated CPU-family definition for `iq2000bf`, including hardware state, argument-buffer layouts, and instruction-field extraction macros.
- Key symbols/config: `IQ2000BF_CPU_DATA` stores `h_pc` and `h_gr[32]`; `GET_H_GR` hardwires register 0 reads to zero and `SET_H_GR` ignores writes to it; `union sem_fields`/`struct argbuf` define decoded operand storage; large `EXTRACT_IFMT_*` macros describe bitfield extraction and branch/jump target computation.
- Dependencies/integration: depends on `cgen-engine.h`; used by decoder, semantics, model, and main loop generation.
- Risks: heavy macro generation makes aliasing of semantic formats easy to miss; branch offsets/jump targets are precomputed during extraction, so semantics depend on these exact formulas; width/endianness assumptions come from CGEN types and arch config.
- Study notes: this header is the ABI contract between decode, semantics, profiling, and execution loops. Start with `IQ2000BF_CPU_DATA`, `argbuf`, and a few `EXTRACT_IFMT_*` macros.
