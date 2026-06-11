# Research: sources/bpftrace/src/config.h

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/config.h`
- Purpose: declares the configuration model and related enums/errors.
- Important symbols/configuration: `ConfigMissingProbes`, `ConfigUnstable`, `CompatibleBPFLicense`; unstable option name constants; `DEPRECATED_CONFIGS`; all config fields and defaults.
- Dependencies/integration: the `Config` instance is embedded in `BPFtrace` and referenced widely at runtime and during codegen/loading.
- Risks: many defaults are feature-macro-dependent (`use_blazesym`, `show_debug_info`); mutable public fields mean callers can bypass validation if they write directly.
- Study notes: `perf_rb_pages=0` means auto-sizing; missing-probe policy defaults to hard error.
