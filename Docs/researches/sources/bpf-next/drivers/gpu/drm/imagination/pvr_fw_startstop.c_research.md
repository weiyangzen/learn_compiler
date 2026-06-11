# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_startstop.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_startstop.c`
- Purpose: hardware sequencing for firmware processor startup and shutdown.
- Important symbols/configuration: `rogue_axi_ace_list_init()`, `rogue_bif_init()`, `rogue_slc_init()`, `pvr_fw_start()`, `pvr_fw_stop()`, `POLL_TIMEOUT_USEC`.
- Dependencies: relies on processor type from `pvr_fw_device`, feature/quirk detection, register read/write/poll helpers, META register access helper, and kernel VM page-catalogue DMA address.
- Integration role: called by the generic FW lifecycle after objects/boot structures are ready. It bridges driver-side FW state to actual GPU reset, wrapper, BIF, SLC, MTS, and boot control registers.
- Risks: hardware sequencing is highly order-sensitive; several conditions branch on architecture or `layout_mars`; shutdown polls many idle/status registers and can fail if any engine is stuck or a debugger keeps META halted.
- Study notes: startup leaves FW CPU in reset while common GPU blocks are brought up, then wrapper/BIF/AXI are configured before release. Shutdown is substantially more complex because it verifies quiescence across multiple subsystems.
