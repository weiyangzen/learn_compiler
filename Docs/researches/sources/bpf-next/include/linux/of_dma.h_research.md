# Research: sources/bpf-next/include/linux/of_dma.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_dma.h`
- DT registration and lookup API for DMA controllers/routers. It lets DMA providers publish translation callbacks and lets clients request slave channels by OF binding.
- Important symbols/config: `struct of_dma`, `struct of_dma_filter_info`, `of_dma_controller_register()`, `devm_of_dma_controller_register()`, `of_dma_router_register()`, `of_dma_request_slave_channel()`, and built-in translators `of_dma_simple_xlate()` / `of_dma_xlate_by_chan_id()`. Real support needs `CONFIG_DMA_OF`.
- Dependencies/integration: combines DT phandle parsing with `dmaengine` objects and devres cleanup (`devm_add_action_or_reset`).
- Risks/study notes: provider callbacks own interpretation of `struct of_phandle_args`; bad binding assumptions will fail late at channel request time. Stub behavior differs: some functions return `-ENODEV`, some `ERR_PTR(-ENODEV)`, some `NULL`.
