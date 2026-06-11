# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gem.h`
- Purpose: GEM object/mapping definitions and exported BO APIs.
- Important symbols/config: `struct panfrost_gem_object` extends shmem with mapping list, GPU usecount, heap RSS tracking, label state, and debugfs metadata; `struct panfrost_gem_mapping` couples a BO to one MMU VA node.
- Dependencies/integration/risks/study: this header is the contract between ioctl/job/MMU/shrinker code; understand `gpu_usecount`, `mappings.lock`, and label lifetime before reading the surrounding implementation.
