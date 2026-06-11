# Research: sources/bpf-next/tools/perf/util/util.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/util.h`
Umbrella utility header exporting global flags, helpers, fallback declarations, and small inline helpers like `host_is_bigendian()`. Integration role is broad and low-level; many perf util files depend on it. Study note: it mixes policy knobs (`exclude_GH_default`, host/guest selection) with generic helpers, so inclusion often brings more global state than expected.
