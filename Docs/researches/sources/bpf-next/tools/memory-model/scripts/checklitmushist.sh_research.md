# Research: sources/bpf-next/tools/memory-model/scripts/checklitmushist.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/checklitmushist.sh`
Purpose: rerun previously recorded litmus-history outputs matching current filters and compare new vs old results. It creates a temporary results tree, selects already-run `.litmus.out` files from `LKMM_DESTDIR`, filters by `LKMM_PROCS`, temporarily redirects `LKMM_DESTDIR` so `runlitmushist.sh` writes fresh outputs, copies them back as `.out.new`, then invokes `cmplitmushist.sh`. Integration role: regression checker for result-history drift. Risks: duplicated `grep -L "^P${LKMM_PROCS}"` filtering is subtle, path canonicalization for `ddir` is hand-rolled, and copy/compare logic assumes the old tree layout exactly mirrors `litmus/`.
