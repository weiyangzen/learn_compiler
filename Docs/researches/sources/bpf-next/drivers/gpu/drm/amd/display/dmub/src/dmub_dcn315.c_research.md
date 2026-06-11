# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
- Purpose: DCN3.1.5 register-table instantiation.
- Important symbols/configuration: `dmub_srv_dcn315_regs` uses DCN31 register offsets but DCN315-specific field macros (`DMUB_DCN315_FIELDS()`), reflecting an interrupt-field change versus plain DCN31.
- Dependencies/integration/risk/study notes: plugged into `dmub_srv_hw_setup()` for `DMUB_ASIC_DCN315`; runtime behavior still goes through DCN31 function implementations. Risk is subtle field mismatch: using DCN31 code with DCN315 masks is only safe if semantic differences are limited to the enumerated fields.
