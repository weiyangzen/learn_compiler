# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_ppgtt.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_ppgtt.c`
- Purpose: implements Gen8+ per-process GTT creation, scratch setup, page-table allocation/free, range clear/insert, huge-page handling, and virtualization notifications.
- Important symbols: `gen8_ppgtt_create()`, `gen8/gen12_pte_encode()`, `gen8_ppgtt_alloc()/clear()/foreach()`, `gen8_ppgtt_insert()`, `gen8_ppgtt_insert_entry()`, `xehp_ppgtt_insert_huge()`, `gen8_init_scratch()`, `gen8_init_rsvd()`.
- Dependencies: GEM object/page-table allocators, scatterlist iteration, VM/page-directory abstractions, cache/PAT policy helpers, LMEM support, vGPU notification/MMIO writes, and GT feature macros such as `HAS_64K_PAGES`, `HAS_LMEM`, `i915_vm_is_4lvl`.
- Integration role: this is the VM backend plugged into `i915_address_space`; higher-level bind/unbind code uses its callbacks for VA range allocation, population, and teardown.
- Risks: heavy dependence on atomic `used` counts and lock ordering; huge-page paths mutate PDE/PTE layout (`is_compact`, 64K/2M markers) and must stay consistent with hardware interpretation; scratch/rsvd handling changes visible VM size.
- Study notes: follow the flow `gen8_ppgtt_create()` -> VM callback assignments -> insert/clear helpers; the file also shows the generational transition from legacy cache-level encodings to explicit Gen12 PAT bits.
