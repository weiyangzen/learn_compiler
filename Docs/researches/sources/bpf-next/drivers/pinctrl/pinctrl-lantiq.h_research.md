# Research: sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.h

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.h`
- Purpose: shared interface/header for Lantiq pinctrl implementations. It defines the SoC description structs, config-packing helpers, and the registration API.
- Important symbols/config: `struct ltq_pinmux_info` is the central contract; it carries pad tables, MFP tables, groups, functions, DT-readable config parameters, optional EXIN/clock data, and the `apply_mux()` callback. `LTQ_PINCONF_PACK/UNPACK_*` encode params into 16-bit arg / 16-bit param fields.
- Dependencies/integration: includes core pinctrl headers and `core.h`; meant to be filled by SoC-specific platform drivers and consumed by `pinctrl-lantiq.c`.
- Risks/study notes: packed pinconf arguments are effectively limited to 16 bits; `apply_mux()`’s `pin` argument must match the generic core’s expectations, which in visible code are tied to the MFP-table index path rather than an abstract GPIO namespace.
