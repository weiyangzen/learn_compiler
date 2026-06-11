# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-preload.h

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-cfg-preload.h`
- Purpose: Header exposing the statically preloaded feature/config descriptors to the preload code.
- Important symbols: `extern` declarations for `strobe_etm4x`, `afdo_etm4x`, `gen_etrig_etm4x`, and `pstop_etm4x`.
- Dependency gate: all declarations are under `CONFIG_CORESIGHT_SOURCE_ETM4X`.
- Integration role: keeps cross-file linkage explicit between preload code and the descriptor definition files.
- Study notes: no local logic; correctness depends on descriptor names staying in sync with the defining translation units.
