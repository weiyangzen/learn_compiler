# Research: sources/binutils-gdb/gprofng/src/Experiment.h

Source group: `group-000468-36e6591ee5a6`
Grouped report: `Docs/researches/groups/group-000468-36e6591ee5a6_research.md`

## `sources/binutils-gdb/gprofng/src/Experiment.h`
- Purpose: declaration of the experiment object that owns experiment metadata, raw/derived event tables, stack maps, archive lookup, Java/OpenMP side data, and user-visible message queues.
- Important symbols/config: public lifecycle/API is `open`, `open_epilogue`, `read_experiment_data`, `get_raw_events`, `base_data_id`, `create_derived_data_view`, `map_*` helpers, archive-copy helpers, and tag/stack accessors. `Exp_status`, `JTHREAD_*`, `CSTCTX_CHUNK_SZ`, `cstk_ctx`, and `cstk_ctx_chunk` describe the intended load/stack pipeline model.
- Dependencies/integration: exposes relationships to `Histable`, `DbeMessages`, `CallStack`, `DataDescriptor`, `PacketDescriptor`, `PRBTree`, `LoadObject`, `SourceFile`, `JThread`, `GCEvent`, `FileData`, and `DefaultMap`; many parser/collector-facing hooks are virtual (`process_*_cmd`) so subclasses can override ingestion behavior.
- Risks: broad public mutable state means many invariants are maintained conventionally rather than encapsulated. The class mixes filesystem/archive concerns, parsing, data-model construction, symbol resolution, caching, and UI/progress interactions, so changes can have wide side effects.
- Study notes: the header is useful as a map of subsystems. Read the protected/private sections to understand which `DATA_*` tables are lazily materialized, which members are caches versus ownership roots, and which hooks are meant for alternate frontends/exporters.
