# Research: sources/bpf-next/kernel/profile.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/profile.c`
Purpose: legacy kernel profiling support using a direct-mapped hit-count buffer indexed by PC range.

Important symbols/configuration: globals `prof_on`, `prof_shift`, `prof_len`, `prof_buffer`; boot parser `profile_setup()` (`__setup("profile=", ...)`); initialization via `profile_init()`; hit recording via `profile_hits()` and `profile_tick()`; `/proc/profile` handlers under `CONFIG_PROC_FS`.

Dependencies: text section bounds `_stext/_etext`, atomic counters, interrupt-register helpers, optional procfs, and architecture-specific `setup_profiling_timer()` weak hook.

Integration role: enables boot-time configured CPU/scheduler/KVM profiling and exports data through `/proc/profile` for tools like `readprofile`.

Risks: this is old-style low-level profiling, so buffer sizing depends on `prof_shift`; too-large shifts disable profiling. `/proc/profile` exposes raw binary layout and assumes userspace tooling understands it. `write_profile()` resets counters and may reprogram timers on SMP.

Study notes: the implementation is intentionally simple: shift PC into a bucket and atomically increment. The proc read path prepends `sample_step` before raw counter data, which is part of the on-disk ABI for readers.
