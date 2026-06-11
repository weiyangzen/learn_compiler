# Research: sources/bpf-next/tools/perf/arch/x86/util/event.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/event.c`
- Purpose: x86-64-specific synthesis of extra kernel mmap records for perf event streams.
- Important symbols: `perf_event__synthesize_extra_kmaps_cb()` filters maps using `__map__is_extra_kernel_map()`, builds a synthetic `PERF_RECORD_MMAP`, and emits it through `perf_tool__process_synth_event()`. `perf_event__synthesize_extra_kmaps()` allocates scratch storage and iterates kernel maps.
- Core details: synthesized record size includes aligned filename storage plus `machine->id_hdr_size`. `event->header.misc` distinguishes host vs guest kernel mappings via `machine__is_host()`.
- Dependencies: perf core map/machine/tool/event abstractions, kernel map naming via `kmap->name`, and `zalloc` for event scratch space.
- Integration role: ensures consumers see extra kernel mappings that are not covered by the normal map set, improving symbolization and address-space reconstruction for x86 perf sessions.
- Risks: only built on `__x86_64__`; 32-bit x86 gets no implementation here. The code manually constructs variable-sized mmap records, so sizing/alignment mistakes would corrupt synthetic event streams.
- Study notes: focus on the event-shaping logic and the distinction between “extra kernel maps” and normal kernel maps. This is synthetic metadata emission, not sampling.
