# Research: sources/bpf-next/include/linux/err.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/err.h`
Canonical kernel error-pointer API. It defines `MAX_ERRNO`, `IS_ERR_VALUE`, `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `ERR_CAST`, `PTR_ERR_OR_ZERO`, and typed variants for `__percpu` and `__iomem`. Integration is pervasive across kernel allocation/lookup APIs that overload pointers with negative errno values. Dependencies are just basic types/compiler annotations plus arch errno constants. The main study point is semantic, not structural: these helpers encode a convention, and misuse usually means dereferencing encoded errors or losing errno provenance.
