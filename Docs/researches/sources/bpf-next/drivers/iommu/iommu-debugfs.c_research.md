# Research: sources/bpf-next/drivers/iommu/iommu-debugfs.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/iommu-debugfs.c`
Purpose: Creates the top-level `/sys/kernel/debug/iommu` directory and emits a boot-time warning that debugfs exposure reduces security.

Important symbols/configuration: Global exported `iommu_debugfs_dir` and `iommu_debugfs_setup()`.

Dependencies/integration/risks/study notes: Minimal core infrastructure for vendor drivers that want debugfs subtrees. Security warning is the main behavior. No complex logic.
