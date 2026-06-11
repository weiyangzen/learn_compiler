# Research: sources/bpf-next/tools/perf/trace/beauty/ioctl.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/ioctl.c`
Central ioctl pretty-printer for `perf trace`: it decodes `_IOC_*` fields, dispatches by ioctl type to generated string tables for tty/DRM/ALSA/KVM/vhost/perf/USB, and falls back to a generic textual `_IOC_(READ|WRITE, type, nr, size)` form. It depends on `trace/beauty/beauty.h`, generated `*_ioctl_array.c` files, and runtime fd metadata (`thread__files_entry`) for the USB major-number special case; the main study risk is sparse/curated coverage, with the file comment explicitly limiting beauty support and noting x86-focused assumptions.
