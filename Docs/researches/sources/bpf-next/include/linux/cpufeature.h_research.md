# Research: sources/bpf-next/include/linux/cpufeature.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpufeature.h`
Optional generic CPU-feature autoprobes for modules under `CONFIG_GENERIC_CPU_AUTOPROBE`, mainly through `module_cpu_feature_match()`. It depends on arch `asm/cpufeature.h` and module device tables; the macro both advertises modalias metadata and blocks init with `-ENODEV` when the feature is absent, so feature numbering and arch definitions are part of the ABI.
