# Research: sources/bpf-next/drivers/s390/cio/chp.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chp.h`
Purpose: CHP public interface and the core `channel_path` data structure.

- Important symbols: status constants `CHP_STATUS_*`, event constants `CHP_ONLINE/OFFLINE/VARY_* /FCES_EVENT`, `struct chp_link` for path+FLA filtering, `struct channel_path` with CHSC descriptor formats and measurement metadata.
- Helpers: `chp_test_bit()` uses big-endian bit numbering; `chpid_to_chp()` indexes `css_by_id(chpid.cssid)->chps[chpid.id]`.
- Dependencies: `chsc.h` for descriptor/measurement types and `css.h` for CSS lookup.
- Integration role: shared contract across CHP management, CHSC event handlers, and subchannel path-event delivery.
- Risks: `css_by_id()` is a dummy single-CSS helper in this subset, so multi-CSSID semantics are intentionally incomplete here.
- Study notes: the header exposes both registration/config APIs and measurement-attribute add/remove hooks used from `chsc.c`.
