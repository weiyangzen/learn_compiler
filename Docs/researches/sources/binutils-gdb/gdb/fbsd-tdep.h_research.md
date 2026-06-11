# Research: sources/binutils-gdb/gdb/fbsd-tdep.h

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/fbsd-tdep.h`
Purpose: public declarations for FreeBSD-independent ABI init plus reusable `info proc` formatting and TLS/solib helpers. Important symbols/config: `fbsd_init_abi`, `fbsd_info_proc_files_*`, `fbsd_info_proc_mappings_*`, `fbsd_get_thread_local_address`, `fbsd_skip_solib_resolver`. Dependencies/integration: consumed by architecture-specific FreeBSD handlers that want shared formatting or TLS lookup without reimplementing kernel layout knowledge. Risks/study: header is intentionally narrow, so behavior lives almost entirely in `fbsd-tdep.c`; study it as the external surface of that implementation.
