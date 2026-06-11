# Research: sources/bpftool/include/linux/bitops.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/bitops.h`
Minimal compatibility header defining `BITS_PER_LONG` from `__WORDSIZE` if needed and `BITS_PER_BYTE`. It exists to satisfy bpftool/libbpf-side userspace builds with lightweight kernel-style constants.

Study note: this is intentionally tiny; any richer kernel bitops behavior must come from other headers or userspace substitutes.
