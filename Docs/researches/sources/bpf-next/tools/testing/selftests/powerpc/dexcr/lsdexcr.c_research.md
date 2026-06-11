# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/lsdexcr.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/lsdexcr.c`
Purpose: introspection tool that prints current DEXCR/HDEXCR/effective bits and explains per-aspect configuration sources. Important functions are `print_dexcr()`, `print_aspect()`, and `print_aspect_config()`, which correlate live SPR state with prctl state and hypervisor-enforced bits. Integration is diagnostic rather than assertive; risk is acknowledged non-atomicity between reading DEXCR, HDEXCR, and prctl state.
