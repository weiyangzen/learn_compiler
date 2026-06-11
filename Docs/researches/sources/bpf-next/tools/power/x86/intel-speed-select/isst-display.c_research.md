# Research: sources/bpf-next/tools/power/x86/intel-speed-select/isst-display.c

Source group: `group-004567-c7b832fd48cb`
Grouped report: `Docs/researches/groups/group-004567-c7b832fd48cb_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/isst-display.c`
- Purpose: presentation layer for ISST data and command results. It emits either text or a hand-built JSON-like structure for packages/dies/power-domains, cTDP, PBF, FACT, CLOS, TRL, and error/status messages.
- Important symbols/config: `format_and_print()`, `print_package_info()`, `isst_ctdp_display_information()`, `_isst_pbf_display_information()`, `_isst_fact_display_information()`, and global formatter state `last_level` / `start`.
- Dependencies: uses topology counts (`get_topo_max_cpus`, `get_cpu_count`), platform traits (`api_version`, `is_clx_n_platform`), and frequency scaling metadata (`isst_get_disp_freq_multiplier`, `isst_get_trl_level_name`).
- Integration role: all user-visible output flows through here from `isst-config.c`. The structures defined in `isst.h` are effectively shaped to match this renderer.
- Risks: manual JSON construction is stateful and brittle; it is not a general serializer and is not thread-safe. Multiple helpers use static buffers. String escaping is not generalized, though most inputs are internal. Output nesting depends on correct caller pairing of `*_start()` / `*_end()`.
- Study notes: `print_package_info()` explains the naming model change between API v1 and TPMI (`powerdomain-%d`). `isst_ctdp_display_information()` is the best map of which fields in `isst_pkg_ctdp_level_info` are considered user-facing.
