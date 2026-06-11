# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-broxton.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-broxton.c`
- Purpose: SoC description file for Broxton and Apollo Lake families, partitioned into multiple UID-addressable communities.
- Important symbols/config: `BXT_*` register offsets and `BXT_COMMUNITY()` macro, many per-subdomain pin tables (`bxt_north_*`, `bxt_west_*`, etc. and corresponding `apl_*` sets), grouped mux functions via `intel_pingroup`/`intel_function`, and ACPI/platform ID tables that select either `bxt_pinctrl_soc_data` or `apl_pinctrl_soc_data`.
- Dependencies/integration: probe uses generic `intel_pinctrl_probe_by_uid`, not per-HID, so UID in the SoC data is significant; PM uses shared `intel_pinctrl_pm_ops`.
- Risks: this file is long because it encodes two related but distinct SoC families in one translation unit; maintenance risk is mostly data duplication and keeping UID-to-subcommunity ordering aligned with firmware enumeration.
- Study notes: some groups intentionally share pins with different function modes, e.g. `uart0b`/`uart1b`/`uart3`; when reading, separate “pads visible in a community” from “pinmux function choices” because both are declared here.
