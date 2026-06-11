# Research: sources/binutils-gdb/sim/ppc/gen-model.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/gen-model.c`
- Purpose/integration: generates model-selection support, model-specific timing tables, and optional/default model helper functions for psim’s performance/model layer.
- Important symbols/risks/study notes: `gen_model_h` emits `model_enum`, defaults, extern maps, and function declarations; `gen_model_c` emits model/helper definitions, default fallbacks, per-model `model_time_*` arrays, `model_time_mapping`, `model_name`, and `model_set`. Risks: much of the emitted API is driven by external parsed tables (`models`, `model_functions`, `model_data`, etc.), so missing `function_type` fields or inconsistent model names fail late during generation.
