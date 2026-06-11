# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-afe-fe-dai.c`
Purpose: shared FE DAI operations for MediaTek AFE memifs, covering buffer programming, dynamic IRQ assignment, stream start/stop, and component suspend/resume register backup.

Important symbols/configuration: exported helpers `mtk_afe_fe_startup()`, `shutdown()`, `hw_params()`, `hw_free()`, `prepare()`, `trigger()`, plus `mtk_dynamic_irq_acquire()/release()` and memif programming helpers `mtk_memif_set_*`. `mtk_afe_suspend()/resume()` handle manual register backup around runtime suspend callbacks.

Dependencies/integration: centered on `struct mtk_base_afe`, `struct mtk_base_afe_memif`, and `struct mtk_base_afe_irq` from `mtk-base-afe.h`; relies on SoC-specific callbacks like `memif_fs`, `irq_fs`, `request_dram_resource`, `runtime_suspend`, and register layout inside each memif/irq descriptor. Exported `mtk_afe_fe_ops` is the standard DAI ops table reused by platform drivers.

Risks/study notes: helper wrappers silently no-op for negative register IDs, which simplifies SoC variance but can hide configuration mistakes. Startup dynamically allocates IRQs unless `const_irq` is used; leaks or mismatches in shutdown would strand scarce IRQ slots. Format handling distinguishes true 32-bit support from 24-bit-in-32-bit aligned modes.
