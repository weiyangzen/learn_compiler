# Research: sources/bpf-next/sound/soc/sdca/sdca_asoc.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_asoc.c`
- Purpose: Core translator from parsed SDCA DisCo metadata into ASoC objects: DAPM widgets/routes, mixer controls, DAI drivers, stream constraints, and `hw_params` register programming helpers.
- Key symbols: `sdca_asoc_count_component()` sizes allocations; `sdca_asoc_populate_dapm()`/`_controls()`/`_dais()` materialize entities into ASoC structures; helpers like `entity_parse_*()` map SDCA entity types to widget kinds and routing semantics; `sdca_asoc_hw_params()` writes cluster, clock, and usage selections.
- Dependencies/integration: consumes `struct sdca_function_data` produced by the parser and uses range/query helpers from `sdca_functions.c`; exported symbols are the main API used by `sdca_class_function.c`.
- Risks/study notes: many paths assume DisCo metadata is internally consistent and fail hard on missing controls/ranges; several comments call out incomplete support, notably clock selectors and multi-dataport mappings; dynamic control/widget creation depends on careful pre-counting, so mismatches between count and populate logic are a key maintenance hazard.
