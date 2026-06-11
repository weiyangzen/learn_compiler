# Research: sources/binutils-gdb/sim/lm32/decode.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/decode.h`
Purpose: generated public interface for LM32 decode and semantic-table initialization, plus instruction/format enums.

Important symbols/configuration: declarations for `lm32bf_decode`, `lm32bf_init_idesc_table`, `lm32bf_sem_init_idesc_table`, `lm32bf_semf_init_idesc_table`; `LM32BF_INSN_TYPE` and `LM32BF_SFMT_TYPE` enums; model/profiling hook declarations.

Dependencies: the generated CPU/semantic code and handwritten model hooks.

Integration role: shared header used by decode, semantics, and engine setup code to agree on instruction IDs and semantic formats.

Risks: enum order is ABI-like inside the simulator because tables index directly by `LM32BF_INSN_*`; any regeneration drift affects multiple generated files at once.

Study notes: the presence of both `sem` and `semf` init entry points mirrors full vs fast semantic backends, as in IQ2000.
