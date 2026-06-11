# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-max.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-max.c`
- Purpose: support for MAX-series satellite hardware, including MXL5xx and MCI/SX8 cards plus LNB/DiSEqC control.
- Important symbols/configuration: module params `fmode`, `fmode_sat`, `old_quattro`; LNB helpers `lnb_command()`, `lnb_set_tone()`, `lnb_set_voltage()`, `lnb_set_sat()`; frontend hooks `max_set_voltage()`, `max_set_tone()`, `max_send_master_cmd()`; attach paths `ddb_fe_attach_mxl5xx()` and `ddb_fe_attach_mci()`.
- Integration role: after `ddbridge-core.c` chooses a MAX/MCI port type, these helpers attach the frontend and override SEC operations so board-level switching logic controls tuner input/LNB wiring.
- Dependencies: local `ddbridge-mci.h`, `mxl5xx.h`, DVB SEC API, register definitions in `ddbridge-regs.h`.
- Risks/study notes: `fmode` changes physical routing semantics quite a lot, especially for quattro/old-quattro mapping. Shared LNB state is link-global and mutex-protected, so misreads can happen if studying per-frontend behavior without following `link->lnb`.
