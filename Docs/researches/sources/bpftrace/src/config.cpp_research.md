# Research: sources/bpftrace/src/config.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/config.cpp`
- Purpose: implements configuration parsing, validation, env loading, rename/deprecation handling, and default user-symbol-cache policy.
- Important symbols/configuration: specialized `ConfigParser<>` for `uint64_t`, `bool`, `std::string`, `UserSymbolCacheType`, `ConfigMissingProbes`, `CompatibleBPFLicense`, `ConfigUnstable`; parser registry `CONFIG_KEY_MAP`; rename map `RENAMED`; env-only keys `ENV_ONLY`; `Config::set()`, `load_environment()`, `is_unstable()`.
- Dependencies/integration: depends on `types.h` enums, utility parsers/string helpers, and `config_parser.h` error types. This file defines how CLI/config/environment values reach the runtime `Config`.
- Risks: environment variable normalization is case-insensitive only after forced uppercasing; defaults depend on ASLR state via `/proc/sys/kernel/randomize_va_space`; deprecated configs are listed in header but not enforced here except renamed/env-only handling.
- Study notes: license parsing is strict string matching; `cache_user_symbols=1` means “leave default,” not a concrete mode.
