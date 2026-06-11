# Research: sources/bpf-next/drivers/ptp/ptp_vclock.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_vclock.c`
- Purpose: software virtual-clock layer stacked on a physical PHC, with independent adjtime/adjfine state implemented via `timecounter/cyclecounter`.
- Important symbols/config: fixed-point constants mirroring the mock clock, global RCU hash `vclock_hash`, `struct ptp_vclock`, and builtin-only exported helpers `ptp_get_vclocks_index()` / `ptp_convert_timestamp()`.
- Dependencies: PTP core internals, timecounter/cyclecounter, RCU hash traversal, and physical clock callbacks such as `getcycles64`, `getcyclesx64`, and `getcrosscycles`.
- Integration role: `ptp_vclock_register()` creates a child PHC device under a physical clock, optionally enabling `gettimex64` and `getcrosststamp` if the parent exposes cycle-based methods.
- Risks: correctness depends on parent cycle reads being monotonic and comparable with `timespec64_to_ns()` conversions; `ptp_convert_timestamp()` may return zero if lookup or mutex acquisition fails; virtual clocks are refreshed periodically to bound timecounter delta growth.
- Study notes: this is not a virtualization transport; it is a local software overlay that lets one physical clock serve multiple independently disciplined virtual PHCs.
