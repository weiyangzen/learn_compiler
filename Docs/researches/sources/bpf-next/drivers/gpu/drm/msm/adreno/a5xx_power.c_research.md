# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_power.c

Source group: `group-001709-621fd8b2c1f9`
Grouped report: `Docs/researches/groups/group-001709-621fd8b2c1f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a5xx_power.c`
- **Purpose:** Handles A5xx GPMU firmware packaging, limits-management setup, thermal/power-collapse configuration, and GPMU startup.
- **Important symbols/config:** `a530_lm_setup()` and `a540_lm_setup()` populate AGC/GPMU shared-message RAM using OPP-derived voltage/frequency data; `a5xx_gpmu_ucode_init()` parses `ADRENO_FW_GPMU` and converts its payload into PKT4 writes in a GPU BO; `a5xx_power_init()` sequences LM setup, SP/TP power collapse, GPMU boot, and LM enable.
- **Dependencies/integration:** Uses `dev_pm_opp` for voltage lookup, `a5xx_flush()/a5xx_idle()` for firmware loading through the CP, and A5xx-specific GPMU registers/message layout.
- **Risks/study notes:** Many thresholds and sequence tables are hard-coded magic values; `_get_mvolts()` returns `0` if an OPP lookup fails and callers do not validate that explicitly; GPMU firmware parsing fails silently for malformed blobs by just returning early, which degrades features rather than crashing.
