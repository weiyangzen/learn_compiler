# Research: sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.c`
Larger shared Legend Silicon DTMB driver covering LGS8913/LGS8GL5/LGS8G75 and some experimental variants, with product-dependent register routing, IF/ADC configuration, auto/manual mode switching, GI autodetection, signal/BER reporting, optional tuner I2C gate, and firmware download for LGS8G75. Core state is `struct lgs8gxx_state`; key module params are `debug` and `fake_signal_str`.

It integrates as a generic DTMB demod frontend via `lgs8gxx_attach()`, using `lgs8gxx_config` to describe IF clocking, ADC polarity, TS mode, tuner address, and product type. Risks/study notes: behavior is highly product-branchy with many magic registers, some metrics are synthetic or coarse (`fake_signal_str`, BER as `err_cnt * 100 / total_cnt`), firmware is mandatory for 8G75, and lock flow depends on repeated resets plus auto-detection heuristics.
