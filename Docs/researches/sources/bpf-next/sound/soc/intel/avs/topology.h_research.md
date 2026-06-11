# Research: sources/bpf-next/sound/soc/intel/avs/topology.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/topology.h`
- Purpose: defines all parsed topology-side data structures used at runtime.
- Important symbols: `struct avs_tplg`, `avs_tplg_modcfg_ext`, `avs_tplg_path_template`, `avs_tplg_path`, `avs_tplg_pipeline`, `avs_tplg_module`, `avs_tplg_init_config`, `avs_tplg_nhlt_config`.
- Dependencies: `messages.h` for shared runtime audio/config structs and UUIDs; list handling; ALSA widget types.
- Integration role: acts as the schema between `topology.c` parsing and `path.c` / `pcm.c` instantiation.
- Risks/study notes: many fields are pointers into per-topology dictionaries rather than copied values; `union` inside `avs_tplg_modcfg_ext` mirrors module-type-specific config expectations and must stay aligned with parser logic and runtime creators.
