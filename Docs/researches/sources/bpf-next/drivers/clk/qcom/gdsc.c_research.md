# Research: sources/bpf-next/drivers/clk/qcom/gdsc.c

Source group: `group-001155-b6b2cbabf478`
Grouped report: `Docs/researches/groups/group-001155-b6b2cbabf478_research.md`

## `sources/bpf-next/drivers/clk/qcom/gdsc.c`
Purpose: generic Qualcomm GDSC implementation that turns hardware power switches into Linux generic power domains.

Important symbols/configuration: `gdsc_check_status()` abstracts whether status is read from `gdscr`, `CFG_GDSCR`, or `gds_hw_ctrl`. `gdsc_toggle_logic()` is the main on/off sequencer: optional regulator enable, collapse-bit update, optional polling, and regulator disable on power-off. `gdsc_enable()` and `gdsc_disable()` add reset handling, clamp I/O handling, mem/peripheral retain bits, `RETAIN_FF_ENABLE`, and optional hardware-trigger mode. `gdsc_init()` programs wait timings, synchronizes software with already-on hardware, handles `ALWAYS_ON`/`VOTABLE`/`HW_CTRL`, and initializes `pm_genpd`. `gdsc_register()` allocates onecell domain data, resolves optional regulators, initializes each domain, and attaches subdomains; `gdsc_unregister()` removes them. `gdsc_gx_do_nothing_enable()` is a special helper for GPU GX domains controlled elsewhere.

Dependencies: regmap, regulators, reset controller API, generic PM domains, device-tree genpd provider registration.

Integration role: this file is the runtime engine behind the `struct gdsc` tables declared in SoC clock drivers such as `gcc-x1e80100.c` and the GPUCC drivers. Those drivers provide static metadata; this code performs the actual sequencing and exposes PM domains to consumers.

Risks: timing behavior is hardware-sensitive and encoded with short fixed `udelay()` and polling timeouts. `gdsc_poll_status()` calls `gdsc_check_status()` twice and treats any nonzero return as success inside the loop, so negative read errors are effectively ignored until timeout. Votable-domain shutdown intentionally skips polling in some cases, which avoids false failures but can hide transient state issues.

Study notes: the key fields from `struct gdsc` are `gdscr`, `gds_hw_ctrl`, `collapse_ctrl/mask`, `pwrsts`, `flags`, `cxcs`, resets, and optional regulator supply. Follow how each flag changes enable/disable sequencing.
