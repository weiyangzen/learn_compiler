# Research: sources/bpf-next/scripts/atomic/gen-atomic-long.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/gen-atomic-long.sh`
- Purpose: generates `include/linux/atomic/atomic-long.h`, mapping `atomic_long_t` operations to `atomic_t` on 32-bit or `atomic64_t` on 64-bit.
- Important symbols: `raw_atomic_long_*` wrappers select implementation with `#ifdef CONFIG_64BIT`; `gen_args_cast()` handles pointer argument casting across 32/64-bit backends.
- Dependencies/integration: sources `atomic-tbl.sh`, consumes `atomics.tbl`, and depends on previously defined `raw_atomic_*` / `raw_atomic64_*` interfaces.
- Risks/study notes: this is mostly type-adaptation glue. Pointer-typed args in operations like `try_cmpxchg` need the cast helpers to preserve signature shape across backend widths.
