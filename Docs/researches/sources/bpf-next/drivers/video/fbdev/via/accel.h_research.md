# Research: sources/bpf-next/drivers/video/fbdev/via/accel.h

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/accel.h`
- Purpose: Constant and prototype header for the VIA acceleration/MMIO engine.
- Important symbols/configuration: Defines MMIO base offsets, cursor/VQ sizes, 2D register addresses, GE command bits, engine status masks, and exported helpers (`viafb_setup_engine`, `viafb_reset_engine`, `viafb_show_hw_cursor`, `viafb_wait_engine_idle`).
- Dependencies: Shared by VIA acceleration and higher-level modesetting code; assumes `struct viafb_par` from other headers.
- Integration role: Encodes the register/bitfield contract that `accel.c` and the rest of the VIA driver use when programming the engine.
- Risks: Large macro surface with chipset-specific subtleties; correctness depends on callers using the right register family/status mask for the detected engine generation.
- Study notes: `VIA_GEC_*`, `VIA_REG_*`, and the `VIA_BITBLT_*` op IDs are the key vocabulary for reading `accel.c`.
