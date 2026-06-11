# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp1033.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1033.c`
- **Purpose/integration:** Board support for VP-1033 DVB-S. Provides STV0299 init tables/config, a tuner `set_params` callback for address `0x61`, and `vp1033_frontend_init()` that powers/resets the board and attaches the demod frontend.
- **Risks/study notes:** The init table and symbol-rate programming are effectively hardware tuning data. `mantis->fe` is assigned only after attach succeeds; next study step is the external `stv0299` driver if tuning behavior matters.
