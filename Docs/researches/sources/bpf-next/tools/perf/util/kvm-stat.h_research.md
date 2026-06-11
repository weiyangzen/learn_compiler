# Research: sources/bpf-next/tools/perf/util/kvm-stat.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat.h`
Public/shared definitions for KVM stat: event-key structures, per-event statistics containers, the `perf_kvm_stat` session object, child/main event-op vtables, exit-reason table layout, and architecture callback declarations. Important build configuration is `HAVE_LIBTRACEEVENT`, which gates most operational APIs and leaves only a no-op default-event helper otherwise. This header defines the extensibility model: each ISA plugs in tables and `kvm_events_ops`, while generic code consumes normalized keys/names. Risk is API sprawl and cross-file coupling; many pieces assume stable field names, event ordering, and caller-owned memory.
