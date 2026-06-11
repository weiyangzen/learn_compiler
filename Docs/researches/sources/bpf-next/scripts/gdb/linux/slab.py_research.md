# Research: sources/bpf-next/scripts/gdb/linux/slab.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/slab.py`
SLUB-debug inspection module providing `lx-slabtrace` and `lx-slabinfo`. Important logic includes freelist decoding (`freelist_ptr_decode()`), object indexing, track aggregation in `slabtrace()`, and cache summary computation in `slabinfo()`. It depends on `CONFIG_SLUB_DEBUG`, `mm.page_ops`, `stackdepot`, generated slab flags, and live SLUB metadata. Risks are high on damaged heaps: this code manually walks slab freelists, decodes hardened pointers, and assumes debug metadata placement.
