# Research: sources/bpf-next/samples/tsm-mr/Makefile

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/tsm-mr/Makefile`
- Purpose / key symbols: builds `tsm_mr_sample.o` when `CONFIG_SAMPLE_TSM_MR` is enabled.
- Dependencies / integration / risks / study notes: plain build hook; the substantive ABI exposure is all in the sample C file.
