# Research: sources/bpf-next/sound/soc/meson/aiu-fifo.h

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-fifo.h`
- Purpose: Public helper API and state container for AIU FIFO users.
- Important symbols/configuration: `struct aiu_fifo` fields (`pcm`, `mem_offset`, `fifo_block`, `pclk`, `irq`) and the helper entry points used by I2S/SPDIF specializations.
- Dependencies/integration: Shared only inside the Meson AIU driver family.
- Risks/study notes: Small header, but `fifo_block` semantics are central because both constraints and DMA end-pointer programming depend on it.
