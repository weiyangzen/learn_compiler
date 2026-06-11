# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sseu.c`
- Purpose: topology discovery and encoding for slice/subslice/EU resources across many Intel GPU generations, plus helpers to export topology and build RPCS power-gating requests.
- Important symbols: `intel_sseu_set_info()`, `intel_sseu_info_init()`, `intel_sseu_make_rpcs()`, `intel_sseu_copy_eumask_to_user()`, `intel_sseu_copy_ssmask_to_user()`, `intel_sseu_dump()`, `intel_sseu_print_topology()`, `intel_slicemask_from_xehp_dssmask()`.
- Generation handling: separate init paths for HSW, BDW, Gen9, Gen11, Gen12, and XeHP+; XeHP switches from slice/subslice semantics to DSS bitmaps and treats the device as a synthetic single slice.
- Data shaping: fuse/MMIO reads populate `slice_mask`, subslice masks, per-subslice EU masks, totals, and power-gating capability booleans. `compute_eu_total()` centralizes EU counting.
- RPCS encoding: `intel_sseu_make_rpcs()` converts a requested execution topology into the render power clock state bits, with Gen11-specific rules for subslice count encoding and `i915/perf` override when exclusive OA streams require stable topology.
- Dependencies: GT uncore MMIO, runtime device info macros, perf state, topology register definitions, bitmap helpers, userspace copy helpers, DRM printers/seq files.
- Integration role: foundational topology source for request configuration, userspace topology queries, performance tooling, and debug output.
- Risks: topology math is highly generation-specific and some assumptions are explicitly synthetic for newer hardware. Bitfield packing for user ABI and RPCS encoding is fragile if max counts change.
- Study notes: read `intel_sseu_info_init()` dispatch first, then one concrete generation path, then `intel_sseu_make_rpcs()` to see how discovered topology is later consumed.
