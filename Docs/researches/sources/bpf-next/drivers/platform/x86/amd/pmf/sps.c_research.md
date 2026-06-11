# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/sps.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/sps.c`
- Purpose: implements AMD PMF “static power slider” handling, mapping Linux `platform_profile` states to PMF firmware power/thermal limit commands.
- Important symbols: global caches `config_store`, `config_store_v2`, `apts_config_store`; loaders `amd_pmf_load_defaults_sps*`; setters `amd_pmf_update_slider()`, `amd_pmf_update_slider_v2()`; profile bridge `amd_pmf_get_pprof_modes()` and `amd_pmf_profile_set()`.
- Dependencies: `pmf.h` types/APIs, PMF firmware command transport via `amd_pmf_send_cmd()`, APMF table fetch helpers, platform profile framework via `devm_platform_profile_register()`.
- Integration role: initialization (`amd_pmf_init_sps()`) pulls firmware default tables, applies balanced defaults, then exposes runtime profile selection through `platform_profile_ops`.
- Risks: the firmware-derived tables are stored in file-scope globals, so the code assumes a singleton-like usage model rather than per-device isolation; index values from firmware (`apts`/`sps_idx`) are used without visible bounds checks; `GET_STT_LIMIT_*` writes into temperature fields through `u32 *` casts, so correctness depends on unseen field layout.
- Study notes: v1 and v2 paths differ materially. v1 stores concrete SPL/SPPT/FPPT/STT values per AC/DC x mode; v2 stores indirection indexes into APTS entries, then translates profile choice into a secondary table lookup.
