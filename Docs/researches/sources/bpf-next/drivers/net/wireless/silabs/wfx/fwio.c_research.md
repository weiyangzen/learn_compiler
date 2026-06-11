# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/fwio.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/fwio.c`
- Purpose: secure firmware bootstrap and SRAM download pipeline. It initializes config/GPR state, wakes the chip, negotiates DCA boot status, selects the right `.sec` firmware image, and streams it into SRAM.
- Important symbols: DCA/SRAM register map constants, `get_firmware()`, `wait_ncp_status()`, `upload_firmware()`, `load_firmware_secure()`, `init_gpr()`, and top-level `wfx_init_device()`. Depends on `hwio.c`, Linux firmware loading, and `wfx_platform_data.file_fw`.
- Integration/risk/study notes: this is firmware ABI-critical and timing-sensitive. Risks include DMA-unsuitable firmware buffers requiring bounce allocation, strict block alignment (`DNLD_BLOCK_SIZE`), opaque boot-status magic values, and fallback behavior for legacy ROM/API combinations. Study with `hwio.h`, `main.c`, and platform data selection in the bus backends.
