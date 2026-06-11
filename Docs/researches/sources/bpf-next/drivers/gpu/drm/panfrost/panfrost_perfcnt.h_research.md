# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_perfcnt.h`
- Purpose: public interface for the Panfrost perf-counter module.
- Important symbols: exports init/fini, per-file close hook, two IRQ completion helpers, and the two user IOCTL entry points.
- Dependencies/integration: included by other Panfrost blocks that dispatch IRQ completion or wire IOCTL/file-close paths.
- Study notes: header is intentionally thin; behavior and locking contract live entirely in `panfrost_perfcnt.c`.
