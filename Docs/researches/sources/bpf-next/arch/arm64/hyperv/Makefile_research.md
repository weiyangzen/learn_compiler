# Research: sources/bpf-next/arch/arm64/hyperv/Makefile

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/hyperv/Makefile`
- Purpose: Builds the arm64 Hyper-V support objects `hv_core.o` and `mshyperv.o`.
- Important configuration: `obj-y` means always built when this directory is selected. Study note: the split matches low-level hypercall helpers vs. platform initialization.
