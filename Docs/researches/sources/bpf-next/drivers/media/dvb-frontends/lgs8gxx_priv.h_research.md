# Research: sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx_priv.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx_priv.h`
Private definitions for the LGS8GXX family driver, including `struct lgs8gxx_state` and bitfield constants for modulation, FEC, interleaver, control-frame, guard interval, and TS output encoding. These macros are used directly by the auto-detect/manual-apply logic in `lgs8gxx.c`.

This file’s integration role is explanatory and structural rather than behavioral. Study note: `curr_gi` stores guard interval as decoded physical lengths (`945`, `595`, `420`) instead of enum values, which matters when reading signal-strength code.
