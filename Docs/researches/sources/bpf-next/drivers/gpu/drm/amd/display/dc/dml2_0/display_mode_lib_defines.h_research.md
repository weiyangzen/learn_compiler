# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_lib_defines.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_lib_defines.h`
- Defines legacy DML compile-time limits and scalar typedefs: `DCN_DML__NUM_PLANE=8`, `DCN_DML__NUM_PWR_STATE=30`, and aliases like `__DML_NUM_PLANES__`, `__DML_MAX_STATE_ARRAY_SIZE__`.
- Exposes behavioral constants used by algorithms: minimum vstartup, return delay, DCFCLK fudge factor, max prefetch vratio, and permanently enables `__DML_VBA_DEBUG__`.
- Imports platform hooks via `dml_depedencies.h`, `dml_logging.h`, and `dml_assert.h`; those are the only visible external dependencies for math/debug helpers and assertions.
- Integration role: this header fixes the dimensionality and numeric behavior of the whole legacy DML model; nearly every struct and helper depends on it.
- Risks:
  - Debug logging is globally enabled here, so production build behavior depends on downstream `dml_print` handling.
  - The typedef comment highlights VBA/DLL interoperability concerns, but `dml_bool_t` is `bool`, so any external ABI assumptions must match compiler layout exactly.
  - The include name `dml_depedencies.h` is visibly misspelled; if mirrored elsewhere this is fine, otherwise it is brittle.
- Study note: the fixed limits explain the large stack/scratch structs and why arrays are preferred over dynamic containers.
