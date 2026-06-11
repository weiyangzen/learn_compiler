# Research: sources/bpf-next/drivers/misc/mei/pci-me.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/pci-me.c`
- Purpose: main PCI driver for classic Intel Management Engine Interface devices across many chipsets.
- Important symbols: very large `mei_me_pci_tbl[]`, `mei_me_probe()`, `mei_me_shutdown/remove()`, PM-domain helpers `mei_me_set_pm_domain()` / `mei_me_unset_pm_domain()`, runtime PM callbacks using `mei_me_pg_enter_sync()` / `mei_me_pg_exit_sync()`.
- Dependencies: PCI, DMA, IRQ, runtime PM, `mei_dev.h`, ME backend helpers and tracepoints.
- Integration role: maps BAR0, initializes `mei_device` with `mei_me_dev_init()`, registers core device, enables MSI when possible, installs threaded IRQ handler, starts firmware link, and overlays a custom PM domain to keep runtime PM in D0i states instead of PCI D3.
- Important configuration: `mei_me_read_fws()` reads FW status from PCI config space; `mei_me_quirk_probe()` lets per-generation config reject invalid pseudo-MEI devices; probe type is asynchronous.
- Risks: start failure is fatal here, unlike CSC; MSI enable/disable and IRQ request/free are mirrored in system suspend/resume and must remain symmetric; runtime PM error paths schedule `reset_work`, so suspend/resume bugs can cascade into link resets.
- Study notes: this file is the reference transport for how `struct mei_device` is expected to be wired to hardware and PM; pair it with `mei_dev.h` when following core state changes.
