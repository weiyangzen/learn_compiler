# Research: sources/bpf-next/drivers/s390/cio/css.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/css.h`
Purpose: CSS public definitions for path grouping, evaluation conditions, driver interface, and `channel_subsystem` structure.

- Important symbols: path-grouping constants, `struct pgid`, `struct css_driver` callbacks (`irq`, `chp_event`, `sch_event`, `probe`, `remove`, `shutdown`, `settle`), `struct channel_subsystem` with CHP table and measurement CUB/ECUB pointers.
- Helpers: `css_by_id()` and `for_each_css` are documented as dummy single-CSS implementations; declarations for slow-path scheduling and workqueue `cio_work_q`.
- Dependencies: local `cio.h` and architecture channel headers.
- Integration role: contract between CSS core and subchannel-type drivers like I/O and CHSC.
- Risks: the single-CSS helper abstraction is intentionally incomplete; callers should not assume broader CSS indexing from this subset.
- Study notes: `CSS_NUM_CUB_PAGES`/`CSS_NUM_ECUB_PAGES` define memory shape later consumed by `chsc_secm()` and CHP measurement reads.
