# Research: sources/bpf-next/drivers/thunderbolt/clx.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/clx.c`
- Purpose: manages high-speed lane low-power states (`CL0s`, `CL1`, `CL2`) on supported routers and ports.
- Important symbols: module param `clx_enabled`; helpers around `LANE_ADP_CS_*` and PMS bits; support checks `tb_port_clx_supported()` and `tb_switch_clx_is_supported()`; public flows `tb_switch_clx_init()`, `tb_switch_clx_enable()`, `tb_switch_clx_disable()`, `tb_port_clx_is_enabled()`.
- Dependencies: `tb.h`; also depends on USB4- and LC-specific helpers like `usb4_port_clx_supported()` and `tb_lc_is_clx_supported()`.
- Integration role: policy/mechanism layer that negotiates CL state enablement on both sides of a link, handles Titan Ridge-specific objections, and updates `sw->clx`.
- Risks: enable path is multi-step and partially transactional; failures after enabling upstream port attempt rollback but still depend on hardware writes succeeding. CL2 is explicitly limited to USB4 v2 routers. Function `tb_port_clx()` initializes `ret` from a config read and then ORs bitmasks into it, which relies on successful read semantics but is somewhat non-obvious.
- Study notes: CLx is suppressed for xdomain links, dual unbonded single-lane links, certain pre-Alder Lake Intel platforms, and devices with `QUIRK_NO_CLX`.
