# Research: sources/bpf-next/drivers/scsi/pcmcia/aha152x_stub.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/aha152x_stub.c`
- **Purpose:** PCMCIA attachment/lifecycle layer for AHA152X-compatible cards.
- **Important symbols/config:** Module params `host_id`, `reconnect`, `parity`, `synchronous`, `reset_delay`, `ext_trans`; lifecycle entry points `aha152x_probe`, `aha152x_config_cs`, `aha152x_release_cs`, `aha152x_resume`; device table `aha152x_ids`.
- **Dependencies/integration:** Uses PCMCIA CIS/resource APIs and hands a filled `struct aha152x_setup` to generic core hooks `aha152x_probe_one()`, `aha152x_release()`, and `aha152x_host_reset_host()`.
- **Risks:** Cleanup assumes `aha152x_release(info->host)` is safe across partial init/failure paths. Resource shaping is simple and card-specific quirks are mostly encoded in config-window selection, so misreported CIS resources would be hard to recover from.
- **Study notes:** This is a conventional “bus glue” file: card detect/config here, transport protocol in the generic AHA core.
