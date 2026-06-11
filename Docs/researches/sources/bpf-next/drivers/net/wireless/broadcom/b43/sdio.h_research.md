# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.h`
- Purpose: conditional SDIO interface for b43, with real declarations under `CONFIG_B43_SDIO` and stubs otherwise.
- Important symbols: `struct b43_sdio` holds the embedded `struct ssb_bus` and IRQ callback state; public functions are `b43_sdio_request_irq`, `b43_sdio_free_irq`, `b43_sdio_init`, `b43_sdio_exit`.
- Dependencies: `linux/ssb/ssb.h`; the stub branch assumes `-ENODEV` is available through included kernel headers in translation units.
- Integration role: lets common b43 code call SDIO hooks unconditionally while build configuration decides whether they are functional or compile to no-ops.
- Risks: the non-SDIO inline stubs silently degrade behavior to “not supported,” so callers must handle `-ENODEV` correctly. The header itself does not include `<linux/errno.h>`, relying on transitive includes.
- Study notes: this is a standard kernel optional-backend pattern. The embedded SSB bus object explains why probe/remove in `sdio.c` revolve around SSB registration rather than directly creating a b43 device.
