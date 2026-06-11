# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp.lds.S

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/hyp.lds.S`
- Purpose: partial-link linker script for nVHE EL2 objects.
- Important symbols/config: lays out `.hyp.idmap.text`, `.hyp.text`, `.hyp.data..ro_after_init`, `.hyp.rodata`, optional `.hyp.event_ids`, aligned `.hyp.data..percpu`, `.hyp.bss`, `.hyp.data`; `PERCPU_INPUT(L1_CACHE_BYTES)` preserves percpu packing.
- Dependencies/integration: relies on `HYP_SECTION`/`BEGIN_HYP_SECTION` macros from hyp image headers and on consumers like `gen-hyprel.c` expecting `.hyp*` section naming.
- Risks/study notes: alignment of `.data..percpu` and event sections is ABI-relevant for runtime mapping and tracing; changes here affect relocation generation, symbol naming, and memory accounting in setup.
