# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/Makefile

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/Makefile`
- Purpose: decoder-side build composition.
- Important symbols/config: `mtk-vcodec-dec.o` aggregates codec-specific backends, driver core, mem2mem layer, stateful/stateless frontends, and PM logic; `mtk-vcodec-dec-hw.o` is the subdevice hardware driver.
- Dependencies/integration: one Kconfig symbol builds both main decoder node and optional hardware-subdevice support.
- Risks/study notes: several referenced files are outside this prompt (`vdec_*` backends, message queue), so behavior here is only the integration skeleton.
