# Research: sources/bpf-next/drivers/remoteproc/rcar_rproc.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/rcar_rproc.c`
- Purpose: Minimal Renesas R-Car Gen3 CR7 remoteproc control driver.
- Important symbols/configuration: `struct rcar_rproc` only stores a reset control. `rcar_rproc_prepare()` walks reserved-memory regions and registers each as an `rproc_mem_entry` carveout using `rcar_rproc_mem_alloc()/release()` with `ioremap_wc()`. `rcar_rproc_start()` requires a nonzero `rproc->bootaddr`, programs it via `rcar_rst_set_rproc_boot_addr()`, then deasserts reset. `rcar_rproc_ops` otherwise reuse generic ELF helpers.
- Dependencies: Remoteproc core, reserved-memory API, reset control, runtime PM, Renesas reset controller API.
- Integration role: Straightforward bridge from generic remoteproc ELF loading to R-Car reset/boot-address hardware.
- Risks and study notes: Device memory is assumed identity-mapped (`da = pa`) and limited to 32-bit addresses. Probe powers the device on via runtime PM and leaves `auto_boot` disabled. There is no custom crash or mailbox signaling in this visible code.
