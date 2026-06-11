# Research: sources/bpf-next/drivers/hwtracing/intel_th/debug.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/debug.c`
- Minimal debugfs bootstrap for Intel TH: creates/removes top-level `debugfs` dir `intel_th`.
- Important symbol: global `struct dentry *intel_th_dbg`.
- Integration/risk: only active when `CONFIG_INTEL_TH_DEBUG` exposes declarations; failure is intentionally non-fatal and collapses to `NULL`.
