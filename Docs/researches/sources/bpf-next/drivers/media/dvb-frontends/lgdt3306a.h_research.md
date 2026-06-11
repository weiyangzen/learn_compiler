# Research: sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.h`
Public configuration header for the LGDT3306A driver. It defines transport-stream mode/polarity enums, `struct lgdt3306a_config` (IF kHz, repeater disable, spectral inversion flag, MPEG mode, TP timing, `xtalMHz`, output `fe` and muxed tuner adapter pointers), and the Kconfig-guarded `lgdt3306a_attach()` prototype.

Integration is by board drivers supplying platform configuration or calling the attach helper directly. Study note: `spectral_inversion` exists in config but the C file mostly programs inversion explicitly during init/tune, so consumers should verify whether the field is actually honored in the visible implementation.
