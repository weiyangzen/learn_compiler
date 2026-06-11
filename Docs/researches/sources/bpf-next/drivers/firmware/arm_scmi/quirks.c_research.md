# Research: sources/bpf-next/drivers/firmware/arm_scmi/quirks.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/quirks.c`
- Purpose: runtime quirk registry/activation framework built on static keys; matches quirks against SCMI vendor, sub-vendor, implementation-version ranges, and optional DT compatible strings.
- Important symbols: `struct scmi_quirk`, `DEFINE_SCMI_QUIRK`, `DEFINE_SCMI_QUIRK_EXPORTED`, `scmi_quirks_table`, `scmi_quirk_signature()`, `scmi_quirk_range_parse()`, `scmi_quirks_initialize()`, `scmi_quirks_enable()`. Current built-ins are `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`.
- Dependencies/integration/risk/study notes: depends on `quirks.h`, OF machine compatible matching, kernel hashtable, and `static_branch_enable`; matching broadens from exact vendor+subvendor to looser signatures in `scmi_quirks_enable()`. Risks include silent overmatching within a hash bucket, malformed range strings disabling a quirk, and reliance on compile-time table maintenance across `.c` and `.h`.
