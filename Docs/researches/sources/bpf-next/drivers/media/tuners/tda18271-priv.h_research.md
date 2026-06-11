# Research: sources/bpf-next/drivers/media/tuners/tda18271-priv.h

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda18271-priv.h`
Purpose: private definitions for TDA18271 internals. Important symbols: 39-byte register index map, `struct tda18271_rf_tracking_filter_cal`, revision/mode enums, `struct tda18271_priv` shared state, debug flag bitmasks, logging macros, and internal helper prototypes. Dependencies/integration: shared across all `tda18271-*` implementation files plus `tuner-i2c.h` hybrid-instance utilities. Risks: `tda_fail()` logs line-numbered errors through the `priv` macro context, which is convenient but couples helpers to a local variable naming convention. Study notes: this header is the schema for the whole driver family; especially note `maps`, `std`, `rf_cal_state`, and the separate `mode/role/gate` concepts.
