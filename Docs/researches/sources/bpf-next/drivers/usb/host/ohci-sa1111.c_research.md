# Research: sources/bpf-next/drivers/usb/host/ohci-sa1111.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-sa1111.c`
- SA-1111 bus glue with SoC reset/clock sequencing and a local-memory workaround for SA-1111 DMA/SDRAM errata.
- Important symbols/config: SA-1111 register macros (`USB_STATUS`, `USB_RESET`, flags), `ohci_sa1111_reset()/start()`, `sa1111_start_hc()/stop_hc()`, probe/remove/shutdown, and use of `usb_hcd_setup_local_mem(..., SZ_64K)`.
- Dependencies/integration: depends on SA-1111 bus APIs and generic OHCI core; static `hc_driver` mirrors the common operations table. Risks/study notes: the bounce/local memory setup is the key ABI/data-path detail here, and shutdown explicitly coordinates core shutdown with device clock/reset state.
