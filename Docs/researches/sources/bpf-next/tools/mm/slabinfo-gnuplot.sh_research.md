# Research: sources/bpf-next/tools/mm/slabinfo-gnuplot.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/slabinfo-gnuplot.sh`
Shell helper to preprocess `slabinfo -X` samples and emit gnuplot PNGs. It supports three modes: preprocess raw stats into `*-slabs-by-loss`, `*-slabs-by-size`, and `*-totals`; plot totals from preprocessed files; or plot slab stats from preprocessed files. Integration role: visualization companion for `slabinfo.c` extended totals output. Risks: heavy use of backticks and unquoted command substitutions, option parsing uses optional getopts arguments awkwardly, and generated plots assume specific `slabinfo -X` text sections/columns.
