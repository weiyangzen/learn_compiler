# Research: sources/bpf-next/samples/bpf/xdp_sample_user.h

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_sample_user.h`
- Purpose: public userspace header for the XDP sample framework, exposing stats-mask enums, exit codes, helper APIs, and convenience macros for skeleton-based sample initialization.
- Key pieces: `enum stats_mask` defines the selectable metric families; `sample_init_pre_load()` sizes maps and sets `nr_cpus` in rodata; `DEFINE_SAMPLE_INIT(name)` expands into a skeleton-specific tracepoint attachment routine; `safe_strncpy()` provides bounded copies with GCC warning suppression.
- Integration/risk/study notes: this is the glue between generated skeletons and the generic framework in `xdp_sample_user.c`; macro-based attachment assumes skeleton field names match the conventional `progs.*` and `links.*` layout; if skeleton names drift, build-time breakage is expected.
