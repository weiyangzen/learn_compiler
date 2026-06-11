# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_sdio.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_sdio.c`
- Purpose: SDIO transport backend: probe/remove, IRQ handling, PM hooks, and register/data copy implementation.
- Important symbols: `struct wfx_sdio_priv`, `wfx_sdio_copy_from_io()/copy_to_io()`, queue-mode buffer ID rotation, DT matches carrying `wfx_platform_data`, `wfx_sdio_probe()`, and suspend/resume WoWLAN handling.
- Integration/risk/study notes: ties DT-compatible selection to firmware/PDS filenames and requires function 1. Risks include buffer-ID wrap semantics (`buf_id_rx % 4`, `buf_id_tx % 32`), mixed in-band vs out-of-band IRQ enablement, and relying on DT because VID/PID is unreliable. Study together with `bus.h`, `main.c`, and SDIO PM behavior.
