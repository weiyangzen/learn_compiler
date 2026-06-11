# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.h

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.h`
- Purpose: SDIO transport public/private interface header, carrying register definitions, core data structures, state enums, and function declarations.
- Important symbols/configuration: `struct brcmf_sdio_dev` is the shared per-card wrapper around `func1`, `func2`, firmware names, IRQ state, SG capabilities, module params, and power state. `struct sdpcmd_regs` documents the SDIO core register block layout used by `offsetof()`-based access in `sdio.c`. Numerous macros define CCCR/F1 misc register offsets, watermark/clock bits, and watchdog timing.
- Integration role: provides the register and type ABI used by both `sdio.c` and lower-level SDIO helper code (`brcmf_sdiod_*`). Also exports externally visible SDIO lifecycle and helper functions such as `brcmf_sdio_probe()`, `brcmf_sdio_remove()`, `brcmf_sdio_isr()`, and `brcmf_sdio_sleep()`.
- Dependencies: Linux SDIO/MMC APIs, skb/firmware types, and firmware naming constants.
- Risks: many constants are literal hardware register offsets/bitfields; silent breakage is likely if reused incorrectly. `struct sdpcmd_regs` layout must stay aligned with hardware expectations because code uses `offsetof()` rather than explicit offsets everywhere.
- Study notes: pair this header with `sdio.c` comments on SDPCM framing. The register macro set is the main glossary for deciphering `sdio.c`.
