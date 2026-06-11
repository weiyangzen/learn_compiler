# Research: sources/bpf-next/drivers/media/dvb-frontends/m88ds3103_priv.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/m88ds3103_priv.h`
Private definitions for the Montage driver: firmware names, chip IDs/types, `struct m88ds3103_dev`, `struct m88ds3103_reg_val`, and the static register-value init tables for different chips and delivery systems. It also pulls in `int_log`, `firmware`, `i2c-mux`, `regmap`, and `math64`, matching the main driver’s implementation strategy.

Its integration role is substantial because the init tables are the behavioral baseline used during tuning and chip init. Study note: `m88ds3103c_dvbs_init_reg_vals` is the only DS3103C table visible here, which explains why the C file uses it for both DVB-S and DVB-S2.
