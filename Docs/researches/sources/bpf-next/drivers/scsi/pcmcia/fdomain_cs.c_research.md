# Research: sources/bpf-next/drivers/scsi/pcmcia/fdomain_cs.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/fdomain_cs.c`
- **Purpose:** Minimal PCMCIA wrapper for Future Domain-compatible SCSI cards.
- **Important symbols/config:** `fdomain_config_check`, `fdomain_probe`, `fdomain_remove`, and device IDs `fdomain_ids`.
- **Dependencies/integration:** Delegates real controller logic to `fdomain_create()`/`fdomain_destroy()` from `fdomain.h`, after acquiring PCMCIA I/O and enabling the socket.
- **Risks:** Almost all behavior is external; this wrapper mainly trusts the generic core once resources are assigned. Manual `request_region()`/`release_region()` sits on top of PCMCIA-assigned resources, so ownership layering is worth checking if refactoring.
- **Study notes:** Good contrast with `nsp_cs.c`: this file is intentionally thin and offloads nearly everything.
