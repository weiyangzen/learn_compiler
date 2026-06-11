# Research: sources/bpf-next/drivers/media/dvb-frontends/dvb-pll.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dvb-pll.h`
Public interface for the simple PLL library: it defines the numeric tuner descriptor IDs, `struct dvb_pll_config`, and the attach prototype. Its main integration role is ABI-like coordination between board drivers and `dvb-pll.c`; the `IS_REACHABLE(CONFIG_DVB_PLL)` stub preserves buildability when the driver is disabled. Study note: the descriptor ID constants must stay synchronized with `pll_list[]` in the C file, so changes here are source-compatibility sensitive.
