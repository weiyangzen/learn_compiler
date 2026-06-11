# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.c

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.c`
- Purpose: SDIO transport implementation, including clock/power management, firmware download, SDPCM framing, RX/TX data path, control path, interrupt/DPC/watchdog machinery, glomming, and suspend-related bus state.
- Important symbols/configuration: `struct brcmf_sdio` is the main runtime state; `struct brcmf_sdio_hdrinfo` describes SDPCM header parsing; `struct brcmf_sdio_count` tracks many debug counters; `brcmf_sdio_bus_ops` exposes the SDIO bus to the common layer; `brcmf_sdio_buscore_ops` provides low-level chip access during chip attach.
- Integration role: SDIO `probe()` allocates transport state, attaches chip info, requests firmware, then `brcmf_sdio_firmware_callback()` downloads firmware/NVRAM, enables function 2, configures host interrupts/watermarks, registers bus ops, and finally enters the common `brcmf_alloc()`/`brcmf_attach()` path. Data/control operations feed the BCDC protocol path rather than msgbuf.
- Dependencies: Linux MMC/SDIO core, chip/core abstractions, firmware loader, BCDC helpers, packet queue utilities, tracepoints, and many Broadcom-specific register conventions defined in `sdio.h`.
- Key flows: clock state machine (`CLK_NONE/SDONLY/PENDING/AVAIL`), KSO/save-restore handling, firmware download into RAM plus NVRAM placement, SDPCM RX header parsing and TX header packing, glom descriptor/superframe handling, DPC worker-driven interrupt bottom half, queued transmit with precedence and flow control, and blocking control frame request/response handling.
- Risks: very stateful concurrency. Interrupt/DPC/watchdog/control waits all coordinate through atomics, wait queues, timers, and workqueues. Small framing mistakes can desynchronize sequence numbers or cause retransmit storms. Glom handling and buffer alignment logic are ABI-sensitive and easy to regress. Firmware callback failure paths are complex and rely on releasing both function devices.
- Study notes: read in this order: probe/firmware bring-up, `brcmf_sdio_dpc()`, RX path (`brcmf_sdio_readframes()` and `brcmf_sdio_rxglom()`), TX path (`brcmf_sdio_txpkt_*()`), then clock/sleep helpers. This file defines the SDPCM wire format in comments and code; that is the critical host/firmware boundary.
