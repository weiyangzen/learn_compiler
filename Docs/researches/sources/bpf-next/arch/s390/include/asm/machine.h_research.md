# Research: sources/bpf-next/arch/s390/include/asm/machine.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/machine.h`
Runtime machine-feature bitmap definitions and helpers. It assigns `MFEATURE_*` indices, exposes `machine_features[1]`, provides set/clear/test helpers, and uses `ALTERNATIVE` in `__test_machine_feature_constant()` so constant feature checks can compile to patched branches. Integration is with any site needing fast feature tests (`machine_has_vm/kvm/lpar/...`); risk is the small fixed bitmap size and silent no-op behavior if callers use out-of-range feature numbers.
