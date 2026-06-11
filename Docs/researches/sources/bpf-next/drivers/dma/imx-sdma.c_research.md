# Research: sources/bpf-next/drivers/dma/imx-sdma.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/imx-sdma.c`
Purpose: dmaengine driver for Freescale/NXP Smart DMA (SDMA), including firmware/script loading, channel context programming, slave/ memcpy/cyclic transfer setup, and interrupt-driven virt-dma operation.

Important symbols/configuration:
- Extensive SDMA register definitions and on-device data structures: `sdma_buffer_descriptor`, `sdma_channel_control`, `sdma_context_data`, `sdma_script_start_addrs`, `sdma_firmware_header`.
- Driver state: `sdma_engine`, `sdma_channel`, `sdma_desc`, plus SoC-specific `sdma_driver_data`.
- Script selection/loading: `sdma_get_pc()`, `sdma_load_context()`, `sdma_load_script()`, `sdma_add_scripts()`, `sdma_load_firmware()`.
- Transfer prep and execution: `sdma_prep_memcpy()`, `sdma_prep_slave_sg()`, `sdma_prep_dma_cyclic()`, `sdma_start_desc()`, `sdma_issue_pending()`.
- Channel/event management: `sdma_config_ownership()`, `sdma_event_enable()/disable()`, `sdma_config_channel()`, `sdma_set_watermarklevel_for_p2p()/for_sais()`.

Dependencies:
- Built on `virt-dma`.
- Depends on DT match data for built-in script address tables, optional external firmware, optional IRAM pool, and GPR event-remap programming.
- Uses clk management, firmware loader, regmap/syscon, OF DMA controller registration.

Integration role:
- This is both a DMA driver and a script-runtime manager: transfer behavior depends on which SDMA script PC is programmed into channel context.
- It exposes a generic dmaengine interface while encoding substantial SoC/peripheral-specific policy.

Risks:
- Firmware/script address handling is central; missing external firmware leaves RAM-script users unavailable.
- `sdma_remove()` calls `sdma_free_chan_resources()` for every channel; that assumes clocks/resources can be disabled safely during teardown.
- `sdma_terminate_all()` frees current descriptors asynchronously via work after a delay, so lifetime assumptions are subtle.
- There is a likely typo in probe: `dmaenginem_async_device_register()` looks inconsistent with normal `dma_async_device_register()` naming.

Study notes:
- The most important concept is that SDMA behavior is script-driven; `peripheral_type` selects PCs, watermark interpretation, and event ownership.
- Different SoCs mainly differ in event count, script address tables, and a few quirks like `ecspi_fixed` and `check_ratio`.
