# Research: sources/binutils-gdb/gold/config.in

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/config.in`
- Purpose: autotools-generated configuration template for `gold`; `configure` turns this into `config.h` with platform, feature, and build-option defines.
- Important configuration symbols:
  - Target/ABI defaults: `GOLD_DEFAULT_{BIG_ENDIAN,MACHINE,OSABI,SIZE}`, `DEFAULT_HASH_STYLE`, `DEFAULT_LD_Z_RELRO`.
  - Feature toggles: `ENABLE_PLUGINS`, `ENABLE_THREADS`, `ENABLE_NLS`, `HAVE_ZSTD`, `HAVE_JANSSON`.
  - Target support gates used by code above: `HAVE_TARGET_32_BIG`, `HAVE_TARGET_32_LITTLE`, `HAVE_TARGET_64_BIG`, `HAVE_TARGET_64_LITTLE`.
  - Environment/system capabilities: large set of `HAVE_*` headers/functions/macros, plus extension-enabling defines like `_GNU_SOURCE`.
- Dependencies/configuration:
  - Enforces inclusion order by erroring if `config.h` is not included before system headers on glibc.
  - Acts as the source of compile-time conditionals seen in `binary.cc` and `compressed_output.cc`.
- Integration role: central compile-time contract between `configure` probes and the C++ sources; determines which codepaths are compiled at all.
- Risks:
  - Misgenerated or stale `config.h` would silently disable ABI backends or compression support via `#ifdef` gating.
  - The file is a template, not authoritative runtime state; research notes should distinguish it from a realized build configuration.
- Study notes: when reading gold sources, treat `HAVE_TARGET_*` and `HAVE_ZSTD` as primary switches that can materially change code availability and behavior.
