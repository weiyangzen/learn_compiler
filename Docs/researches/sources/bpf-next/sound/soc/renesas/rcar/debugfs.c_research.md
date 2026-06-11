# Research: sources/bpf-next/sound/soc/renesas/rcar/debugfs.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/debugfs.c`
- Purpose: debugfs inspection surface for non-Gen1 devices; dumps ADG clock info plus per-module status/register windows for each playback/capture stream.
- Important symbols/config: `rsnd_debugfs_show()` walks active module chain via `for_each_rsnd_mod`, prints `status`, and delegates to each module’s optional `debug_info`; `rsnd_debugfs_reg_show()` is the raw register dumper used by module-specific debug callbacks.
- Dependencies/integration/risks: depends on `debug_info` hooks implemented in `src/ssi/ssiu/mix/dvc/ctu/cmd/dma` and on physical/base address helpers from `gen.c`. Main limitation is observability only for connected modules; ADG is special-cased because it is not in `io->mod[]`.
