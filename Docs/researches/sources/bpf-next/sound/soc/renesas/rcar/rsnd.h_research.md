# Research: sources/bpf-next/sound/soc/renesas/rcar/rsnd.h

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/rsnd.h`
- Purpose: internal ABI for the R-Car sound driver family; declares pseudo-register enum, module types/ops, per-stream/per-DAI/per-driver state, helper macros, and cross-file APIs.
- Important symbols/config: `enum rsnd_reg` and its index macros are the register contract with `gen.c`; `struct rsnd_mod_ops` defines lifecycle/data-path hooks; `struct rsnd_dai_stream`, `struct rsnd_dai`, and `struct rsnd_priv` are the central graph/runtime objects; status-shift/add/call macros encode the lifecycle state machine used by `core.c`.
- Dependencies/integration/risks: every other `rsnd` file includes this header. Study note: understanding `RSND_MOD_*` ordering, `io->mod[]`, `component_dais[]`, and generation flags is prerequisite to reading the implementation. Risk is macro density: behavior like lifecycle ordering, channel normalization, or DT parsing is often hidden behind compact helpers.
