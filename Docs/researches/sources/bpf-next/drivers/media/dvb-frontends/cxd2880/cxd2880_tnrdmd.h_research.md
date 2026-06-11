# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.h`
Primary internal/public control header for the tuner/demod state machine. It defines chip IDs, state/diversity/clock/output/XTAL enums, interrupt bit masks, config IDs, GPIO modes, PID/LNA config structures, creation parameters, and the main `struct cxd2880_tnrdmd` state object with cached configuration memory and runtime state. It also declares the full control API and the `slvt_unfreeze_reg` macro complementing `slvt_freeze_reg`. Study note: this header encodes almost all policy/state invariants; many APIs require `SLEEP` or `ACTIVE` and explicitly reject `SUB` mode, so callers must respect lifecycle discipline.
