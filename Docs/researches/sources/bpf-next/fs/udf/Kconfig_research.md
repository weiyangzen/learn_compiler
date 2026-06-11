# Research: sources/bpf-next/fs/udf/Kconfig

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/Kconfig`
- Declares the `UDF_FS` build option as a tristate for the UDF filesystem.
- Build-time dependencies are encoded via `select BUFFER_HEAD`, `CRC_ITU_T`, `NLS`, and `LEGACY_DIRECT_IO`; those choices match the implementation’s use of buffer heads, CRC validation, charset handling, and direct I/O paths.
- Integration role: this is the top-level configuration switch that controls whether the UDF objects in the Makefile are built and linked.
- Risk/study note: there are no tunables here beyond enable/module/disable; runtime behavior comes from mount flags and code paths, not Kconfig parameters.
