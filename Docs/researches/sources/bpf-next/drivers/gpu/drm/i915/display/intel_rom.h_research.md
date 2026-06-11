# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.h`
- Purpose: public API for the ROM reader abstraction.
- Important symbols/config: exposes SPI and PCI constructors plus read/find/size/free helpers over opaque `struct intel_rom`.
- Dependencies and integration: used by code that needs raw option ROM access without knowing the transport.
- Risks and study notes: ownership is explicit through `intel_rom_free()`; the header does not describe backend limitations, so callers need the `.c` behavior for assumptions like ROM size and block-read semantics.
