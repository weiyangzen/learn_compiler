# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.h`
- Purpose: small API header for VGA access/control.
- Important symbols/configuration: declares `intel_vga_read()`, `intel_vga_disable()`, and VGA arbiter registration helpers; also declares `intel_vga_reset_io_mem()`.
- Dependencies: only forward-declares `struct intel_display`.
- Integration role: exposes the minimal surface needed by display init/sanitize code.
- Risks: `intel_vga_reset_io_mem()` is declared but not present in the visible implementation, so its definition is elsewhere or pending; that mismatch is worth checking if tracing callers.
- Study notes: use it mainly to locate externally visible VGA lifecycle hooks; most interesting logic lives in `intel_vga.c`.
