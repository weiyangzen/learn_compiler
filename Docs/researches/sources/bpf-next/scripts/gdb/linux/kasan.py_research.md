# Research: sources/bpf-next/scripts/gdb/linux/kasan.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/kasan.py`
Single-purpose command that maps a kernel memory address to its KASAN shadow address using `mm.page_ops`. Important pieces are `KasanMemToShadow`, its lazy `page_ops()` initialization, and `kasan_mem_to_shadow()`. It depends on generated config flags and backend-provided `KASAN_SHADOW_SCALE_SHIFT`/`KASAN_SHADOW_OFFSET`. Visible risk is logic correctness: `invoke()` rejects when `CONFIG_KASAN_SW_TAGS` is set because it tests `if not generic or sw_tags`, which does not match the constructor’s enable condition.
