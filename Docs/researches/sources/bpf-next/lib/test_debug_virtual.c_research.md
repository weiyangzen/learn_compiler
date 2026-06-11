# Research: sources/bpf-next/lib/test_debug_virtual.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_debug_virtual.c`
- Purpose: tiny module for `CONFIG_DEBUG_VIRTUAL` testing by calling `virt_to_phys()` on a vmalloc-range VA and on a slab allocation, then logging results.
- Important symbols: global `foo`, `test_debug_virtual_init()`, `test_debug_virtual_exit()`, `module_init/module_exit`.
- Dependencies/config: `virt_to_phys`, `VMALLOC_START`, `kzalloc_obj`, `kfree`; optional MIPS include is gated by `CONFIG_MIPS`.
- Integration role: loadable smoke test for virtual/physical address debug instrumentation.
- Risks/study notes: deliberately probes `VMALLOC_START`; behavior is for debug validation, not normal driver use. Runtime output matters more than data flow.
