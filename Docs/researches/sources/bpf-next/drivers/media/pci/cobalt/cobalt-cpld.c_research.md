# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.c`
- Purpose: CPLD bus access, status reporting, and SI570 clock programming for Cobalt.
- Important symbols: `cpld_read()`/`cpld_write()` use BAR1 bus windowing; `cobalt_cpld_status()` dumps board telemetry; `multipliers[]` enumerates legal SI570 `hsdiv*n1` products; `cobalt_cpld_set_freq()` computes/register-programs SI570 output frequency with verification retries.
- Dependencies: `cobalt_bus_read32/write32`, CPLD register map conventions, BAR1 bus bridge.
- Integration role: supports diagnostics and output timing generation, especially for HDMI output clock setup in V4L2 path.
- Risks: clock programming is heavily hardware-specific and only validates register echo, not actual output lock; `cpld_write()` uses a `u16 val` but calls a 32-bit bus write helper; magic constants and retry semantics are undocumented beyond comments.
- Study notes: this file is the only place where user-requested output pixel clock is converted into SI570 register fields.
