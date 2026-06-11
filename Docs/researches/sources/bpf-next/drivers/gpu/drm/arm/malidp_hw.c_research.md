# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_hw.c`
Hardware-variant backend for DP500/550/650: defines per-variant format tables, layer maps, AFBC modifiers, scaling coefficient tables, query/config-mode/modeset hooks, rotation-memory sizing, memwrite enable/disable, IRQ handlers, and the `malidp_device[]` ops table. Critical symbols are `malidp_hw_get_format_id()`, `malidp_format_get_bpp()`, `malidp*_query_hw()`, `malidp*_modeset()`, `malidp_de_irq()`/`malidp_se_irq()`, and the variant-specific memwrite/config-valid behavior. Risks/study notes: lots of hardware-specific magic constants and state machines (`MW_*`), AFBC/format special cases, PM-suspended IRQ sharing paths, and correctness hinging on register-map differences encoded in `malidp_device[]`.
