# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.c`
- Purpose: manages legacy VGA decode, VGA plane shutdown, IO/MMIO access routing, and VGA arbitration client registration.
- Important symbols/configuration: `intel_vga_disable()`, `intel_vga_read()`, `intel_vga_register()/unregister()`, and helpers around GMCH control, VGA decode detection, PCI IO decode toggling, and arbiter callbacks.
- Dependencies: uses PCI config access, `vgaarb`, raw VGA port I/O (`inb/outb`), display MMIO helpers, and register definitions from `intel_vga_regs.h`. Platform behavior is split heavily by `DISPLAY_VER` and platform flags (`dgfx`, `valleyview`, `cherryview`, etc.).
- Integration role: early display init/sanitize path uses this to neutralize BIOS VGA state so modern KMS paths can run without legacy decode side effects; it also cooperates with multi-GPU VGA arbitration.
- Risks: the code intentionally mixes GPU-local decode control with bridge-level VGA routing. Comments show reboot/hang and bridge-forwarding edge cases; getting the order wrong can break takeover from `vgacon` or cause RMbus no-claim issues.
- Study notes: `intel_vga_disable()` is the core routine. Read it with `intel_vga_set_decode()` to understand how runtime arbitration differs from one-time boot-time cleanup.
