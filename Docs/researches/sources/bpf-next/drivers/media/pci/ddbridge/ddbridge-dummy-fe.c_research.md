# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-dummy-fe.c`
- Purpose: minimal dummy DVB-C frontend used when `dummy_tuner` is requested for certain `ddbridge` cards.
- Important symbols: `struct ddbridge_dummy_fe_state`, exported `ddbridge_dummy_fe_qam_attach()`, and `ddbridge_dummy_fe_qam_ops`.
- Behavior: reports permanent lock in `ddbridge_dummy_fe_read_status()`, zero BER/SNR/strength/uncorrected blocks, and no-op init/sleep/get_frontend. `set_frontend()` only forwards to tuner `set_params` and closes the I2C gate if present.
- Dependencies/integration: used by `demod_attach_dummy()` in `ddbridge-core.c`; depends on DVB frontend core only.
- Risks/study notes: it is intentionally fake hardware behavior, so any caller expecting real signal metrics or tuning state will get misleading “always locked” semantics.
