# Research: sources/bpf-next/tools/perf/trace/beauty/kvm_ioctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/kvm_ioctl.sh`
Build-time generator for `KVM_*` ioctl name arrays by parsing `kvm.h` `_IO*` macros keyed on `KVMIO`. It intentionally filters out several arch-specific or conflicting names, so integration is selective rather than exhaustive; if kernel headers rename, reformat, or add overlapping ioctl numbers, the generated table can silently diverge.
