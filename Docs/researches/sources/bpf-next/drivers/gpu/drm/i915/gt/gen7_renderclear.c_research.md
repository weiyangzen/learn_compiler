# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen7_renderclear.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen7_renderclear.c`
Purpose: builds a batch buffer that clears thread-local GPR residue on gen7/HSW by running a media pipeline kernel across enough threads to saturate hardware.
Key symbols: `batch_vals` sizing logic in `batch_get_defaults()`; batch builders (`gen7_fill_surface_state`, `gen7_fill_binding_table`, `gen7_fill_interface_descriptor`); emitters for SBA/VFE/IDL/media objects; `gen7_setup_clear_gpr_bb()` as the public entry.
Dependencies/integration: includes precompiled clear kernels (`ivb_clear_kernel.c`, `hsw_clear_kernel.c`), emits media pipeline commands into a mapped VMA, and uses engine-specific thread-count defaults based on GT level.
Risks/study notes: layout is offset-sensitive and uses manual chunk allocators; correctness depends on the hardcoded surface/kernel layout and primitive count being sufficient to touch every HW thread.
