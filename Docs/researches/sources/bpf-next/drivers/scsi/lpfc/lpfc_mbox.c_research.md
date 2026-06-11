# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_mbox.c

Source group: `group-003227-f018fe94f249`
Grouped report: `Docs/researches/groups/group-003227-f018fe94f249_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_mbox.c`
- Purpose: builds, queues, issues, times, and cleans up mailbox commands for the lpfc HBA across legacy SLI2/3 and newer SLI4 paths.
- Important symbols/configuration: `lpfc_mbox_rsrc_prep`/`lpfc_mbox_rsrc_cleanup` manage the standard mailbox DMA side buffer; many helpers are pure command formatters (`lpfc_config_link`, `lpfc_init_link`, `lpfc_reg_rpi`, `lpfc_reg_vfi`, `lpfc_reg_fcfi`, `lpfc_request_features`, `lpfc_sli4_config`); queue helpers `lpfc_mbox_put/get` and `lpfc_mbox_cmpl_put` manage serialized mailbox execution.
- SLI split: older paths mostly fill `MAILBOX_t`; SLI4 paths use `mqe` bitfield setters, optional embedded vs non-embedded payloads, and explicit SGE bookkeeping in `lpfc_sli4_mbx_sge_set/get`, `lpfc_sli4_config`, and `lpfc_sli4_mbox_cmd_free`.
- Dependencies/integration: tightly coupled to `lpfc_mem.c` pool allocation, `lpfc_logmsg.h` logging, hardware layout headers (`lpfc_hw*.h`, `lpfc_sli*.h`), PCI DMA APIs, and discovery/login code via mailbox callbacks and `ctx_buf`/`ctx_ndlp`/`ctx_u`. `lpfc_config_port` is especially integration-heavy: it programs PCB layout, host/port get-put pointers, BAR-based addresses, and HBQ/ring topology.
- Completion flow: several routines are chained state machines in mailbox form, e.g. RDP page A0 -> A2 -> link stats via `lpfc_mbx_cmpl_rdp_page_a0`, `lpfc_mbx_cmpl_rdp_page_a2`, and `lpfc_mbx_cmpl_rdp_link_stat`.
- Risks: resource ownership is manual and subtle; some functions return `0/1`, others negative errno. Non-embedded SLI4 config can partially allocate pages and return a shorter payload than requested, so callers must validate lengths. Endianness/bitfield conversions are easy to get wrong, especially where DMA buffers are byteswapped in place.
