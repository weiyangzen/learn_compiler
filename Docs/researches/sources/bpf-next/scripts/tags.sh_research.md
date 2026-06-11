# Research: sources/bpf-next/scripts/tags.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/tags.sh`
- Purpose: generates `tags`, `TAGS`, `gtags`, or `cscope` indexes over the kernel tree, with kernel-aware source discovery and regex augmentation.
- Important symbols/configuration: source collectors (`all_sources`, `all_compiled_sources`, `all_kconfigs`), mode handlers (`docscope`, `dogtags`, `xtags`), and large `regex_*` arrays for tagging macros that normal ctags would miss.
- Dependencies/integration: depends on environment like `SRCARCH`, `SUBARCH`, `srctree`, `ALLSOURCE_ARCHS`, and external tools (`ctags`/`etags`, `gtags`, `cscope`, `realpath`). It knows about generated `.cmd` files for compiled-source mode.
- Risks/study notes: behavior varies significantly by tool flavor and environment. Regex maintenance is high-risk because broken patterns silently degrade index quality rather than failing loudly.
