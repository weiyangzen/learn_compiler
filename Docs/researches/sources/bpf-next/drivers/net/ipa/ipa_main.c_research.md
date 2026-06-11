# Research: sources/bpf-next/drivers/net/ipa/ipa_main.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_main.c`
- Top-level platform driver: probes matched IPA hardware, assembles subsystem init/config/setup phases, selects firmware-loading strategy, and coordinates teardown/remove paths.
- Important symbols: `ipa_setup()` performs post-GSI setup requiring immediate commands; `ipa_config()` performs powered register/memory/interrupt/endpoint/resource/modem configuration; `ipa_probe()` stages `ipa_reg_init()`, `ipa_mem_init()`, `gsi_init()`, `ipa_endpoint_init()`, `ipa_smp2p_init()`, runtime PM bring-up, optional firmware load, and `ipa_setup()`.
- Risks/study notes: version-specific hardware init is centralized here (`ipa_hardware_config_*()`); `ipa_hardware_config_qsb()` appears to overwrite QMB0 read settings when `qsb_count > 1` because the second-master block uses `val = ...` instead of `|=`; the remove path intentionally aborts cleanup if modem stop fails, preferring leak over possible crash.
