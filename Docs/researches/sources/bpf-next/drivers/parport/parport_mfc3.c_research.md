# Research: sources/bpf-next/drivers/parport/parport_mfc3.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_mfc3.c`
- Purpose: Amiga Multiface 3 parallel-port backend built on an MC6821 PIA, translating Centronics signals to parport semantics and sharing one Amiga interrupt line across cards.
- Important symbols/config: `control_pc_to_mfc3()` / `control_mfc3_to_pc()` and `status_mfc3_to_pc()` perform the signal mapping; `mfc3_data_forward()` / `mfc3_data_reverse()` switch the PIA data-direction register by toggling `PIA_DDR`. `pp_mfc3_ops` exports the backend to the core.
- Dependencies/integration: depends on Zorro bus discovery (`zorro_find_device`), Amiga IRQs (`IRQ_AMIGA_PORTS`), PIA register layout from `<linux/mc6821.h>`, and generic parport registration/IRQ helpers.
- Risks/study notes: shared interrupt management is global via `use_cnt` and `this_port[]`; the ISR scans all possible cards and checks each board’s interrupt bit. `mfc3_save_state()` / `mfc3_restore_state()` manipulate `pddrb` in both data and status paths, which looks subtle enough to audit closely against the intended PIA A/B register usage.
