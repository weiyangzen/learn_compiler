# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus_regs.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus_regs.h`
Register and bit definitions for GPIO and GMBUS0-5. Important configuration points: GPIO direction/value bits, GMBUS rate selection, command cycle encodings, byte-count limits (`256` vs `511` on Gen9+), status flags, and `GMBUS_2BYTE_INDEX_EN`. Integration role: used by both hardware-transfer and bit-banging paths; risks lie in mixing display MMIO bases across GMCH/PCH/VLV families.
