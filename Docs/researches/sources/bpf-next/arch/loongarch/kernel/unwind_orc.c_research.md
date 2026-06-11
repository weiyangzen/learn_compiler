# Research: sources/bpf-next/arch/loongarch/kernel/unwind_orc.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/unwind_orc.c`
- Full ORC unwinder backend for LoongArch, including vmlinux/module lookup, lookup-table acceleration, fallback handling for generated code, and frame reconstruction logic.
- Key pieces are `orc_find()`, `__orc_find()`, module/ftrace special cases, `unwind_init()` table validation plus `orc_lookup[]` precomputation, and `unwind_next_frame()` which interprets `struct orc_entry` fields (`sp_reg`, `fp_reg`, `ra_reg`, `type`).
- `bt_address()` remaps return PCs from per-CPU exception handler copies or vector slots back to canonical function text, which is important for meaningful backtraces through exception stubs.
- Module support sorts `.orc_unwind_ip`/`.orc_unwind` pairs together in `unwind_module_init()` so binary search works after load.
- Risks/study notes: if no ORC entry exists, it falls back to a fake frame-pointer rule and marks the unwind unreliable; stack bounds checking is explicit via `stack_access_ok()`; lookup corruption disables the unwinder early.
