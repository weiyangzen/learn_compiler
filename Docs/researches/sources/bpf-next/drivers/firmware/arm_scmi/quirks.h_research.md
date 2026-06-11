# Research: sources/bpf-next/drivers/firmware/arm_scmi/quirks.h

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/quirks.h`
- Purpose: public quirk declaration/usage header, compiling either real static-branch checks or no-op stubs depending on `CONFIG_ARM_SCMI_QUIRKS`.
- Important symbols: `DECLARE_SCMI_QUIRK`, `SCMI_QUIRK(_qn, _blk)`, declarations for `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`, plus init/enable prototypes.
- Dependencies/integration/risk/study notes: consumers embed quirk-local fixup snippets behind `SCMI_QUIRK(...)`; disabled-config mode still compiles the guarded code via `if (0)` which preserves syntax checking. Study this with `quirks.c` to understand how a named static key becomes a local runtime patch point.
