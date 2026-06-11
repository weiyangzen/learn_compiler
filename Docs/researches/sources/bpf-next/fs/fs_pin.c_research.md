# Research: sources/bpf-next/fs/fs_pin.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fs_pin.c`
- **Purpose:** Manages `struct fs_pin` membership in mount/superblock pin lists and coordinates destruction with waiters.
- **Important symbols:** `pin_insert` links a pin into both mount and superblock lists; `pin_remove` unlinks and wakes waiters by setting `done = 1`; `pin_kill` invokes the pin’s `kill` callback or waits for another thread’s kill/removal to complete; `mnt_pin_kill` and `group_pin_kill` repeatedly drain lists.
- **Dependencies/config:** Uses global `pin_lock`, per-pin waitqueue lock, `hlist_*`, RCU read sections, and `real_mount`.
- **Integration role:** Provides the low-level synchronization used when mounts or mount groups need to tear down active pins safely.
- **Risks:** `pin_kill` relies on careful `done` state transitions (`0`, `-1`, `>0`) and mixed RCU/spinlock sequencing; misuse of the callback contract could deadlock or use-after-free.
- **Study notes:** The key detail is that callers loop until the list head disappears; `pin_kill` may drop RCU and sleep while another actor completes removal.
