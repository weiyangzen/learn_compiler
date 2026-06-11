# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_amdv1.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_amdv1.c`
Purpose: concrete instantiation of the generic IOMMU PT implementation for AMDv1. Important configuration is `PT_FMT amdv1`, supported features including dynamic top, range flushes, and AMD table encryption/coherence, plus forced-enabled features for normal builds. Integration role: compiling this file through `iommu_template.h` emits the AMDv1-specific exported `pt_iommu_*` symbols. Study note: most logic is in headers; this file is the feature-selection point.
