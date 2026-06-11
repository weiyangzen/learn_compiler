# Research: sources/bpf-next/drivers/watchdog/bcm_kona_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/bcm_kona_wdt.c`
- Purpose: Broadcom Kona secure watchdog driver with a “secure register” access pattern and optional debugfs diagnostics.
- Important symbols/config: control/count registers, `SECWDOG_WD_LOAD_FLAG` busy indication, resolution field handling (`SECWDOG_CLKS_SHIFT`, `SECWDOG_DEFAULT_RESOLUTION`), and static global `bcm_kona_wdt_wdd`.
- Hardware behavior: `secure_register_read` polls until the hardware clears the load flag, masking reserved bits. Timeout is represented as ticks with programmable resolution, so `set_resolution` and `set_timeout_reg` jointly determine range/precision.
- Dependencies/integration: DT-compatible `"brcm,kona-wdt"`, watchdog core registration, and optional debugfs (`CONFIG_BCM_KONA_WDT_DEBUG`) exposing control/current counts and maximum observed busy-loop iterations.
- Risks: many operations can fail with `-ETIMEDOUT` if the secure load flag never clears; callers generally propagate this. `get_timeleft` returns an `unsigned int` but directly returns negative error codes from `secure_register_read`, which will wrap if actually triggered.
- Study notes: this file is worth studying for its secure-register polling abstraction and for how resolution changes the watchdog’s effective maximum timeout without changing counter width.
