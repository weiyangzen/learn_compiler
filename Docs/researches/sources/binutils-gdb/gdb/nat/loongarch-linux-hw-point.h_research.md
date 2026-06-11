# Research: sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.h`
- Purpose: Linux/LoongArch declarations for debug-register regset layout, change-bit utilities, per-LWP arch-private state, and ptrace-backed helpers.
- Important symbols/configuration: `struct loongarch_user_watch_state`, `LOONGARCH_DEBUG_NUM_SLOTS`, `dr_changed_t`, `DR_MARK_*`/`DR_CLEAR_CHANGED`/`DR_HAS_CHANGED`, and `struct arch_lwp_info`.
- Dependencies/integration: shared by `loongarch-linux-hw-point.c` and `loongarch-linux.c`; requires the generic debug-state definitions from `nat/loongarch-hw-point.h`.
- Risks/study notes: change tracking is bitset-based; the headers explicitly assume the bit width can represent every hardware slot.
