# Research: sources/bpf-next/drivers/clk/meson/parm.h

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/parm.h`
Purpose: low-level bitfield helper header used by Meson clock primitives.

Important symbols/configuration: mask macros `PMASK`, `SETPMASK`, `CLRPMASK`; extraction/set macros `PARM_GET` and `PARM_SET`; `struct parm { reg_off, shift, width; }`; inline helpers `meson_parm_read()` and `meson_parm_write()` using regmap.

Dependencies: `linux/bits.h` and `linux/regmap.h`.

Integration role: this is plumbing for regmap-backed clock code elsewhere in the Meson subsystem, standardizing how packed register fields are described and accessed.

Risks: `meson_parm_read()` ignores the return code from `regmap_read()`; `PARM_SET` assumes callers already provide a value fitting the field width; `MESON_PARM_APPLICABLE` treats width zero as “unused field”.

Study notes: this header is small but foundational. Most Meson clock parameter structs mirror `struct parm`, so understanding these helpers makes the PLL/mux/divider descriptions easier to decode.
