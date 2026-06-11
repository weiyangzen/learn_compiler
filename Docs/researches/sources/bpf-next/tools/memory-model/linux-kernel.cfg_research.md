# Research: sources/bpf-next/tools/memory-model/linux-kernel.cfg

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/memory-model/linux-kernel.cfg`
Purpose: Herd/LKMM visualization and model-selection configuration file. Important configuration: selects `linux-kernel.def`, `linux-kernel.bell`, `linux-kernel.cat`, variant `lkmmv2`, and graph rendering knobs such as `squished`, `fontsize`, spline edges, and relation colors (`hb`, `co`, `mb`, `wmb`, `rmb`). Dependencies/integration: consumed by memory-model tooling rather than compiled code. Risks/study notes: this file is presentation- and model-selection-oriented; semantic changes mostly come from the referenced `.def`/`.cat` files.
