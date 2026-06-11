# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.h

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.h`
- Purpose: public interface for the CPTS module, including ESTF timer control and RX/TX timestamp hooks.
- Important symbols/config:
  Declares `struct am65_cpts_estf_cfg` and the exported APIs `am65_cpts_create/release`, timestamp helpers, PHC index getter, nanosecond time getter, ESTF enable/disable, and suspend/resume.
  Provides stubbed inline fallbacks when `CONFIG_TI_K3_AM65_CPTS` is disabled.
- Dependencies/integration:
  Used by NUSS and QoS; the compile-time stubs let those modules build even without CPTS support.
- Risks:
  As with switchdev/QoS headers, semantics change with config: callers must treat no-op stubs as feature absence rather than success of real hardware work.
  The disabled-config `am65_cpts_ns_gettime()` returns `0`, which could be dangerous if higher layers forget to gate feature use.
- Study notes:
  This header cleanly shows which CPTS services the rest of the driver expects: PHC registration is hidden, while packet timestamp and EST timer hooks are explicit.
