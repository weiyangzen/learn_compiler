# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_drv.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_drv.c`
- Main DRM/KMS entrypoint for ARM PL110/PL111 CLCD over the AMBA bus. It allocates `drm_device`, discovers panel/bridge endpoints from DT, selects variant quirks, wires IRQ/MMIO, and registers fbdev/KMS support.
- Important symbols: `pl111_modeset_init()` sets mode limits and attaches a bridge; `pl111_amba_probe()/remove()/shutdown()` manage lifecycle; `pl111_gem_import_sg_table()` rejects PRIME imports when device-specific reserved memory is enforced; `pl111_id_table` maps AMBA IDs to `pl111_variant_data`.
- Dependencies: Linux AMBA/OF/reserved-memory APIs, DRM atomic helpers, panel/bridge helpers, GEM DMA helpers, and local variant hooks from `pl111_versatile.*` and `pl111_nomadik.*`.
- Integration role: central coordinator for variant-specific setup, display-pipe init (`pl111_display_init()` from unseen code), vblank enablement, and user-visible DRM registration.
- Risks/study notes: comments already call out a pageflip/vsync race and missing state readback; endpoint scan keeps the last panel/bridge found rather than enforcing a single match; reserved-memory mode intentionally narrows dma-buf interoperability.
