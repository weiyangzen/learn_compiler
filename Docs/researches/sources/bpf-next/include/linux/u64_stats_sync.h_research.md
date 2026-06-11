# Research: sources/bpf-next/include/linux/u64_stats_sync.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/u64_stats_sync.h`
- Purpose: architecture-aware helper for race-safe 64-bit statistics updates/readout, especially on 32-bit systems.
- Important symbols/configuration: `struct u64_stats_sync`, `u64_stats_t`, read/set/add/sub/inc helpers, update-begin/end helpers with optional IRQ save/restore, and fetch-begin/retry reader loops. Behavior bifurcates on `BITS_PER_LONG == 64`.
- Dependencies: seqcount/seqlock, `asm/local64.h` on 64-bit, `string.h` on 32-bit.
- Integration role: common pattern for network and driver stats where readers need tear-free 64-bit snapshots without heavyweight locking.
- Risks: documented usage constraints matter: writer-side mutual exclusion and preemption discipline are mandatory, and several-counter snapshots are not globally consistent. Naming is subtle: the seqcount path is used on 32-bit, while 64-bit is mostly a no-op wrapper around `local64`.
- Study notes: the header comment is unusually strong and should be treated as normative usage guidance.
