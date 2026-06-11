# Research: sources/bpf-next/drivers/video/fbdev/simplefb.c

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/simplefb.c`
- Purpose: minimal framebuffer driver for firmware/bootloader-initialized displays. It does not program a display engine; it only exposes an already-valid linear framebuffer as fbdev.
- Important symbols/config:
  - Static defaults: `simplefb_fix`, `simplefb_var`, `PSEUDO_PALETTE_SIZE`.
  - Runtime state: `struct simplefb_par` stores palette, mapped memory/resource bookkeeping, and optional clocks/regulators/genpd attachments.
  - Input parsing: `simplefb_parse_dt()` reads `width`, `height`, `stride`, `format`, and optional reserved-memory; `simplefb_parse_pd()` does the same from platform data.
  - Lifecycle helpers: `simplefb_clocks_*()`, `simplefb_regulators_*()`, `simplefb_attach_genpds()`, `simplefb_destroy()`.
- Dependencies: fbdev core, OF/device-tree parsing, reserved memory, write-combined I/O mapping, aperture ownership, common clock framework, regulators, generic power domains, and optional `struct simplefb_format` definitions from `linux/platform_data/simplefb.h`.
- Integration role: platform driver `simple-framebuffer`, matched by DT compatible string. `probe()` parses firmware-provided mode/format info, claims/mapps framebuffer memory, keeps supporting resources powered, acquires aperture ownership, and registers a framebuffer. `remove()` just unregisters; real cleanup happens in `fb_destroy`.
- Risks:
  - The driver deliberately treats several resource failures as non-fatal (failed `request_mem_region`, missing clocks/regulators) and continues, which preserves boot displays but weakens guarantees.
  - No modesetting or validation beyond the supplied format string; bad firmware data becomes userspace-visible directly.
  - Cleanup responsibilities are split between error paths and `fb_destroy()`, so refactoring must preserve that contract.
- Study notes: this is a “preserve firmware state” driver, not a hardware driver. The most important logic is resource retention, not rendering.
