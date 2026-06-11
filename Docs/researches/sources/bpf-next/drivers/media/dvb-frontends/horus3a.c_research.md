# Research: sources/bpf-next/drivers/media/dvb-frontends/horus3a.c

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/horus3a.c`
Sony Horus3A DVB-S/S2 tuner driver with compact power-save management and a single main tuning routine `horus3a_set_params()` that computes divider, VCO/gain control, and LPF cutoff from frequency plus symbol rate. Key symbols are the `horus3a_priv` state, `horus3a_enter_power_save()` / `leave_power_save()`, and `horus3a_attach()`, which performs initial programming based on `xtal_freq_mhz` and then wires `dvb_tuner_ops` into an existing frontend. Dependencies are standard I2C + DVB tuner integration; risks are a weak/no explicit hardware-ID probe, many ignored write failures in setup/power-save helpers, and a narrow accepted crystal set (27/24/16 MHz) despite generic-looking config docs.
