# Research: sources/bpf-next/sound/soc/soc-topology.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-topology.c`
- Purpose: parser/loader/unloader for ASoC topology firmware blobs, creating dynamic controls, DAPM widgets/routes, topology-defined FE DAIs/links, and configuring existing physical DAIs/backend links.
- Important symbols/config:
  - `struct soc_tplg` holds parser state, pass number, firmware cursor, component/card context, and optional vendor ops tables.
  - Parsing is multi-pass (`SOC_TPLG_PASS_*`) to ensure manifest/vendor/control/widget/PCM/graph/BE-DAI/link ordering.
  - `io_ops[]` maps topology control op IDs to generic handlers from `soc-ops.c` and DAPM control helpers.
  - Control builders: `soc_tplg_control_dmixer_create()`, `_denum_create()`, `_dbytes_create()` plus TLV handling.
  - DAPM builders: `soc_tplg_dapm_widget_create()`, `soc_tplg_dapm_graph_elems_load()`, `soc_tplg_dapm_complete()`.
  - PCM/DAI/link builders: `soc_tplg_dai_create()`, `soc_tplg_fe_link_create()`, `soc_tplg_dai_config()`, `soc_tplg_link_config()`.
  - Public entry points: `snd_soc_tplg_component_load()` and `snd_soc_tplg_component_remove()`.
- Dependencies:
  - ALSA/ASoC topology UAPI structs, DAPM, kcontrol creation/removal, DAI registration, PCM runtime addition/removal, vendor callback hooks in `snd_soc_tplg_ops`, and component `dobj_list` tracking.
- Integration role:
  - Converts binary topology firmware into live ALSA/ASoC objects and lets component drivers extend parsing via vendor-specific handlers.
  - Also configures already-registered physical DAIs and pre-existing backend links rather than only creating new objects.
- Risks:
  - Header validation uses `payload_size == 0` directly, not `le32_to_cpu`, which works only because zero is endian-invariant but is stylistically uneven.
  - Bounds checks are strict but scattered; parsing depends on many struct `size`/`priv.size` fields being sane.
  - Topology unload order is pass-reversed and relies on accurate `dobj.type` tagging; mismatches can leak objects or remove in the wrong phase.
  - `snd_soc_find_dai_link()` matches `name`/`stream_name` with `strstr`, so partial matches are accepted.
- Study notes:
  - The multi-pass design is the key architectural choice: vendor metadata can initialize driver state before controls/widgets consume it.
  - Read alongside `soc-topology-test.c` for concrete examples of accepted and rejected binary layouts.
