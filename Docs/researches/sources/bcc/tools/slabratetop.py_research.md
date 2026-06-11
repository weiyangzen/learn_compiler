# Research: sources/bcc/tools/slabratetop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/slabratetop.py`
- Purpose: periodic top-style summary of `kmem_cache_alloc()` activity, aggregated by slab cache name and total allocated bytes.
- Important symbols: BPF `counts` map keyed by `info_t{name}` with `val_t{count,size}`; `kprobe__kmem_cache_alloc` reads `cachep->name` and `cachep->size`.
- Dependencies/config: BCC batch map ops detection, `/proc/loadavg`, `subprocess.call("clear")`; hard stop for Linux `6.8+`; embeds compatibility structs/workarounds for hidden slab internals on older kernels.
- Integration role: this is a compatibility-heavy BCC tool bridging kernel allocator internals to a simple per-cache rate dashboard.
- Risks/study notes: tightly coupled to unstable kernel slab definitions; the large embedded compatibility block is the main maintenance hotspot; output is per-interval and clears the map each round.
