# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_hpd.h`
- Purpose: declares the HPD-specific GPIO wrapper and public constructors/accessors.
- Important symbols: `struct hw_hpd` extends `struct hw_gpio` with `regs`, `shifts`, and `masks`; `HW_HPD_FROM_BASE` performs the layered downcast.
- Dependencies: includes `hpd_regs.h`; depends on base GPIO/linkage types declared elsewhere.
- Integration role: lets ASIC-specific code create HPD objects with the correct register tables while higher layers still operate on `struct hw_gpio_pin`.
- Risks/study notes: the base/derived cast chain is deep (`hw_gpio_pin` -> `hw_gpio` -> `hw_hpd`), so correctness depends on the embedding layout staying stable.
