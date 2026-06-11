# Research: sources/bpf-next/drivers/video/fbdev/acornfb.h

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/acornfb.h`
Purpose: local hardware/header companion for `acornfb.c`, defining palette layouts, per-device parameter structs, VIDC timing structs, and VIDC20 register bitfields.

Important symbols/configuration:
- `VIDC_PALETTE_SIZE` and `VIDC_NAME` are only defined under `HAS_VIDC20`.
- `union palette` models both old VIDC and VIDC20 palette word layouts.
- `struct acornfb_par` carries runtime state: device pointer, screen end, DRAM/VRAM sizing, monitor type, DPMS flag, full palette cache, and `pseudo_palette`.
- `struct vidc_timing` holds the synthesized timing register set programmed by `acornfb_set_timing()`.
- Large `#define` blocks enumerate VIDC20 control register encodings: `VIDC20_CTRL_*`, `VIDC20_ECTL_*`, `VIDC20_DCTL_*`.

Dependencies:
- Includes `asm/hardware/iomd.h` only when `HAS_VIDC20`; the rest is shared driver-local structure/bitfield metadata.
- Consumed directly by `acornfb.c`.

Integration role:
- Encapsulates ABI-like hardware register definitions so the implementation can build register words symbolically instead of using magic numbers everywhere.

Risks:
- This header assumes `VIDC_PALETTE_SIZE` exists when `struct acornfb_par` is compiled; practically that means the driver is really built for VIDC20-capable configurations.
- Bitfield structs for hardware palette words are implementation-sensitive; in-kernel code often tolerates this for fixed architectures, but it is still layout-sensitive C.

Study notes:
- The useful reading order is `struct acornfb_par`, then `struct vidc_timing`, then the `VIDC20_*` register macros.
- `EXTEND8`/`EXTEND4` are defined but not used in the visible source subset.
