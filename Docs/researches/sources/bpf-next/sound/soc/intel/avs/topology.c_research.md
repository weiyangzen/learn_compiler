# Research: sources/bpf-next/sound/soc/intel/avs/topology.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/topology.c`
- Purpose: parses Intel AVS-specific topology manifest/vendor tokens into in-memory dictionaries, path templates, pipelines, modules, bindings, init configs, NHLT blobs, and control metadata.
- Important symbols: generic token parsing machinery (`avs_tplg_token_parser`, `avs_parse_tokens()`); dictionary helpers; object builders for module/pipeline/path/path-template; load hooks `avs_manifest`, `avs_widget_load`, `avs_dai_load`, `avs_link_load`, `avs_control_load`; exported `avs_load_topology()` / `avs_remove_topology()`.
- Dependencies: ALSA SoC topology structures, AVS token IDs from `uapi/sound/intel/avs/tokens.h`, topology runtime structs from `topology.h`, control callbacks, and machine-description helpers from `utils.h`.
- Integration role: this is the parser that turns firmware topology blobs into the templates later consumed by `path.c` and `pcm.c`.
- Risks/study notes: parsing is size/offset driven and sensitive to malformed tuple blocks; several sections mix structured tuples with raw payload blobs; dynamic SSP/TDM string rewriting is conditioned on “singular” machine configuration; copier gateway instance may be auto-filled from board data if topology leaves it zero.
